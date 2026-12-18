# How RBAi Scholar handles your data

This page says where RBAi Scholar runs, how it handles keys and traffic, what it logs and for how long, and which
companies see your searches. We checked each statement against the live service's settings and code on 18 December 2026, and we update
the page when any of them changes. To report a security problem, follow [SECURITY.md](../SECURITY.md).

## Where it runs

RBAi Scholar runs on Amazon Web Services (AWS), in the us-east-1 region in Northern Virginia, and on Cloudflare.

- Amazon API Gateway receives every request sent to `scholar.thedreamlabinnovations.com`. It accepts only HTTPS with
  TLS 1.2 or later, and it passes each request to AWS Lambda functions in us-east-1.
- Our Lambda functions send each search to a Cloudflare Worker. The Worker's placement is set to `aws:us-east-1`, so
  Cloudflare runs it in the data center closest to that region.
- The Worker turns each search by meaning into an embedding, the list of numbers that such a search compares. It uses the
  Qwen3-Embedding-0.6B model on Cloudflare Workers AI, in our own Cloudflare account. Cloudflare chooses which of its
  data centers runs the model.
- The Worker then searches Cloudflare Vectorize, Cloudflare Durable Objects and Cloudflare D1 databases in Eastern
  North America. Keyword searches and phrase lookups also use Amazon OpenSearch Service in us-east-1. OpenSearch
  accepts only HTTPS with TLS 1.2 or later, and it encrypts its data on disk and between its nodes.
- Each account holds an email address and its API key. We keep accounts in Azure Database for PostgreSQL, in
  Microsoft's Central US region.
- Amazon DynamoDB in us-east-1 holds the daily search counts and the sign-in tokens of MCP clients.

## Keys and traffic

- You get a key after you confirm your email address with a one-time code. Each address has one active key, and
  regenerating it retires the old one.
- Send the key in the `x-api-key` header or as `Authorization: Bearer`. MCP clients with OAuth, such as claude.ai and
  ChatGPT, can sign in instead, and then they hold a sign-in token rather than your key.
- An MCP client that can't set headers can put the key in the address as `?key=`. Our logs record only the route,
  never the full address, but your own tools might record it. So use a header or sign-in when you can.
- API Gateway checks each key and limits how fast it can send requests. The service counts each key's searches per
  day, the counts reset at 00:00 UTC, and the [REST API page](api.md#keys) lists the limits.
- Our Lambda functions call the Worker over HTTPS. They sign each call with HMAC-SHA256 and a secret that only our
  own services hold, and the Worker refuses any call without a valid signature. Your key is never sent to the Worker.
- We store sign-in tokens only as SHA-256 hashes. The key behind each token is stored encrypted with AES-256-GCM
  under that token, so it can't be read without the token.
- Our code writes no key or token to any log. A warning line can name a key, but only by its internal API Gateway ID.
  API Gateway's own access logs, execution logs and data tracing are all off.
- On 18 December 2026 we searched all the logs we held, which cover 30 days. The 529,540 lines in the service's five
  log groups held no key or token, and the 344,421 lines of its sign-in and account functions held no email address.

## What we log, and for how long

- Since 18 December 2026, no log line holds the text of a search, the filters you set, the identifiers of the papers
  you look up, or the arguments of an MCP tool call. We tested this on the live service that day. We sent 16 requests
  that carried 23 marked values, and none of the values appeared in the service's five AWS log groups.
- For each request, the logs keep the route, the method, the status and the time taken. They also keep the key's
  plan, how many searches the key has made that day, and the name of the app that sent the request when the app gives
  one.
- Search lines also keep the kind of search, how many results it asked for and returned, whether it set filters, the
  length of the query in characters and the number of terms in quotes. MCP lines keep the MCP method and the tool's
  name. Error lines keep the error's name, code and status.
- Sign-in lines keep only the domain of your email address, the part after the @.
- AWS deletes these logs automatically after 30 days.
- The Worker's log lines keep timings, counts and the kind of any error, and Cloudflare keeps them for up to 7 days.
  Cloudflare also keeps a record of each call to the Worker for up to 7 days, with the call's metadata and headers.
  Those headers hold our signature and no key, and the search travels in the body of the call, not in that record.
- We don't log IP addresses. To limit searches made without a key, we count them per address per day, and we store
  each count under a SHA-256 hash of the address. DynamoDB deletes each count a few days after its day ends.
- We don't store your searches or their results anywhere else.
- Before 18 December 2026, the logs kept the first 120 characters of each search made through the REST API, and the
  PMID or DOI sent to the similar, references and citing routes. Older Worker lines could also quote a search term in
  an error message. These older lines are deleted as they reach their 30-day or 7-day limit, so the last of them will
  be gone by the end of January 2027.

## Who sees your searches

- Only AWS and Cloudflare see the text of a search, because they run the service for us. We send no search to any
  other AI, search or analytics company.
- Workers AI runs the embedding model inside our Cloudflare account. Cloudflare's
  [Workers AI data usage page](https://developers.cloudflare.com/workers-ai/platform/data-usage/) says that Cloudflare
  doesn't keep the input or output of a standard request after answering it, and doesn't use that content to train
  AI models.
- Paper records come from OpenAlex under CC0, and we copy them into our own index. So your searches never go to
  OpenAlex.
- Azure holds account records only. Resend sends the one-time sign-in codes, so it receives your email address and
  the code. Razorpay handles payments for Pro keys. Neither of them sees your searches.

## Security reviews

- No outside firm has run a penetration test on RBAi Scholar, and we have no SOC 2 or ISO 27001 report.
- Our own code reviews cover sign-in, keys and payments. A one-time code works once, expires after 10 minutes and
  stops working after 5 wrong guesses. Managing a key or upgrading to Pro needs the session token that entering the
  emailed code returns.
- Every push to the service's code runs a scan for secrets.
- Every RBAi Scholar tool only reads. None of them can change any data.

## Questions

Report a security problem privately, as [SECURITY.md](../SECURITY.md) explains. For questions about your data, write
to hari@thedreamlabinnovations.com. The [privacy policy](https://thedreamlabinnovations.com/privacy-policy) covers all
of The Dream Lab Innovations' services.
