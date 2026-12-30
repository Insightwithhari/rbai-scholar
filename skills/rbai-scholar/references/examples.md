# Worked examples

Each example gives the user's request, the call to make and what came back when it was run on 30 December 2026. RBAi Scholar keeps adding papers, so a later run can return a slightly different list. Treat the papers named here as what to expect near the top, not as a fixed answer.

## Contents

1. A question in plain words
2. Exact terms
3. A question with one required term
4. Filters for study type and year
5. Checking a reference list
6. Papers like one paper
7. What a paper cites
8. Which papers cite a paper
9. Writing the answer
10. When a call fails

## 1. A question in plain words

The user asks: "How do chaperones prevent protein aggregation?"

Call `search_corpus` with `{"query": "how do chaperones prevent protein aggregation", "topK": 5}`. Over REST, send the same body to `POST /search`, which also works without a key.

What came back, in order:

1. "Chaperone-like food components: from basic concepts to food applications", Food & Function, 2018, DOI 10.1039/c7fo01902e, PMID 29955734
2. "Protein Folding Assisted by Chaperones", Protein and Peptide Letters, 2005, DOI 10.2174/0929866053587165, PMID 15777275
3. "Aha1 Can Act as an Autonomous Chaperone to Prevent Aggregation of Stressed Proteins", Journal of Biological Chemistry, 2014, DOI 10.1074/jbc.m114.590141, PMID 25378400
4. "EFFECT OF SURFACTANTS ON THE PREVENTION OF PROTEIN AGGREGATION DURING UNFOLDING AND REFOLDING PROCESSES-COMPARISON WITH MOLECULAR CHAPERONE α -CRYSTALLIN", Journal of Dispersion Science and Technology, 1999, DOI 10.1080/01932699908943842, no PMID
5. "Molecular Chaperone Functions in Protein Folding and Proteostasis", Annual Review of Biochemistry, 2013, DOI 10.1146/annurev-biochem-060208-092442, PMID 23746257, 1,502 citations

What to do next: read the abstracts. The first paper is about chaperone-like molecules in food, and the fourth compares surfactants with a chaperone, so they suit a question about food or formulation better than one about how chaperones work. Papers 2, 3 and 5 are about chaperones themselves, and paper 5 is the broad review to start from.

## 2. Exact terms

The user asks: "Papers since 2015 on BRCA1 and homologous recombination, not in mouse."

Call `search_corpus_keyword` with `{"query": "BRCA1 AND \"homologous recombination\" NOT mouse", "yearFrom": 2015, "topK": 5}`. Over REST, add `"mode": "keyword"`.

The answer said that many papers contain these words, so it ranked them from the 800 strongest word matches. Its first three papers:

1. "BRCA1/2 Signaling and Homologous Recombination Deficiency in Breast and Ovarian Cancer", Future Oncology, 2021, DOI 10.2217/fon-2021-0072, PMID 34058833
2. "BRCA1/BARD1 ubiquitinates PCNA in unperturbed conditions to promote continuous DNA synthesis", Nature Communications, 2024, DOI 10.1038/s41467-024-48427-6, PMID 38769345
3. "Homologous recombination-deficient high-grade serous ovarian cancers exhibit distinct morphological features", International Journal of Gynecological Cancer, 2026, DOI 10.1016/j.ijgc.2026.104690, PMID 42091345

Every paper contains BRCA1 and the adjacent words "homologous recombination".

## 3. A question with one required term

The user asks: "How does MDM2 relate to the stability of mutant p53?"

Call `search_corpus` with `{"query": "role of \"MDM2\" in stabilising mutant p53", "topK": 5}`.

The answer opened with the note: Records must contain "MDM2". The rest of the question is matched on meaning. Its first three papers:

1. "Stabilization of the MDM2 Oncoprotein by Mutant p53", Journal of Biological Chemistry, 2001, DOI 10.1074/jbc.c000781200, PMID 11152666
2. "MdmX Protects p53 from Mdm2-Mediated Degradation", Molecular and Cellular Biology, 2000, DOI 10.1128/mcb.20.3.1001-1007.2000, PMID 10629057
3. "Functional interplay between MDM2, p63/p73 and mutant p53", Oncogene, 2014, DOI 10.1038/onc.2014.359, PMID 25417702

## 4. Filters for study type and year

The user asks: "Meta-analyses since 2020 on whether SGLT2 inhibitors reduce hospitalisation in heart failure."

Call `search_corpus` with `{"query": "do SGLT2 inhibitors reduce hospitalisation in heart failure", "studyType": ["meta-analysis"], "yearFrom": 2020, "topK": 5}`. The filters carry "meta-analyses" and "since 2020", so the query keeps only the question.

All five papers were meta-analyses from 2020 on. The first two:

1. "SGLT2 inhibitors in patients with heart failure: a comprehensive meta-analysis of five randomised controlled trials", The Lancet, 2022, DOI 10.1016/s0140-6736(22)01429-5, PMID 36041474, 1,075 citations
2. "Efficacy and Safety of SGLT2 Inhibitors in Heart Failure: Systematic Review and Meta-Analysis", ESC Heart Failure, 2020, DOI 10.1002/ehf2.13169, PMID 33586910

## 5. Checking a reference list

The user asks: "Are these real: PMID 21376230, 10.1038/s41586-021-03819-2, 10.9999/not-a-doi?"

Call `get_papers` with `{"ids": ["21376230", "10.1038/s41586-021-03819-2", "10.9999/not-a-doi"]}`. All three cost one search.

It found 2 of the 3:

- "Hallmarks of Cancer: The Next Generation", Douglas Hanahan and Robert A. Weinberg, Cell, 2011, DOI 10.1016/j.cell.2011.02.013, PMID 21376230
- "Highly accurate protein structure prediction with AlphaFold", John Jumper and others, Nature, 2021, DOI 10.1038/s41586-021-03819-2, PMID 34265844

It listed 10.9999/not-a-doi as not in RBAi Scholar and suggested checking it at https://doi.org or PubMed. Tell the user that the first two are real, and that the third isn't in RBAi Scholar and needs checking there.

## 6. Papers like one paper

The user asks: "Find papers like PMID 21376230 from 2020 onwards."

Call `find_similar_papers` with `{"id": "21376230", "yearFrom": 2020, "topK": 5}`.

The paper itself was left out. The first two:

1. "Hallmarks of cancer—Then and now, and beyond", Douglas Hanahan, Cell, 2026, DOI 10.1016/j.cell.2025.12.049, PMID 41616779
2. "Hallmarks of cancer—the new testament", Open Biology, 2021, DOI 10.1098/rsob.200358, PMID 33465324

The fifth, "Returning to the Hallmarks of Cancer: A Brief Review and Revision", has no PMID, so cite it by its DOI, 10.31579/2690-1919/200.

## 7. What a paper cites

The user asks: "What does PMID 21376230 cite?"

Call `get_references` with `{"id": "21376230", "topK": 5}`.

The answer said the paper references 255 works and that 71 of them are in RBAi Scholar, listed with the most similar to the paper first. The first was "Cancer-related inflammation, the seventh hallmark of cancer: links to genetic instability", Carcinogenesis, 2009, DOI 10.1093/carcin/bgp127, PMID 19468060.

Tell the user how many of the references RBAi Scholar holds, because the list leaves out the rest.

## 8. Which papers cite a paper

The user asks: "Which papers cite PMID 21376230?"

Call `get_citing_papers` with `{"id": "21376230", "topK": 5}`.

The answer said the paper is cited 67,073 times, that 37,559 of the citing papers are in RBAi Scholar, and that it keeps the 500 most cited of them. The first was "Fundamentals of cancer metabolism", Science Advances, 2016, DOI 10.1126/sciadv.1600200, PMID 27386546.

## 9. Writing the answer

For example 4, a good answer reads like this:

> Yes. A meta-analysis of five randomised trials with 21,947 participants found that SGLT2 inhibitors reduced cardiovascular death or hospitalisation for heart failure (hazard ratio 0.77, 95% CI 0.72 to 0.82) (Vaduganathan et al., 2022, The Lancet, DOI 10.1016/s0140-6736(22)01429-5, PMID 36041474). An earlier meta-analysis of seven trials with 16,820 patients found a hazard ratio of 0.71 (0.64 to 0.78) for the time to a first hospitalisation for heart failure (Butler et al., 2020, ESC Heart Failure, DOI 10.1002/ehf2.13169, PMID 33586910). I searched RBAi Scholar on 30 December 2026 for meta-analyses from 2020 on. It holds more than 24 million biomedical abstracts but not all of PubMed.

Every number comes from the two abstracts, and every paper is cited by its DOI and PMID.

## 10. When a call fails

**No key or sign-in.** `POST /papers` sent without a key answered HTTP 401 with the code `missing_api_key` and the message "An API key is required. Send it as the x-api-key header or as Authorization: Bearer <key>." The MCP endpoint answered an unsigned request with HTTP 401 and a `WWW-Authenticate: Bearer resource_metadata=...` header. Ask the user to sign in when the app asks, or to set their key. Neither request counted.

**A paper that isn't in RBAi Scholar.** `find_similar_papers` with `{"id": "10.9999/not-a-doi"}` answered: "DOI 10.9999/not-a-doi is not in RBAi Scholar, so there is no stored embedding to find similar papers from. The paper may still exist: RBAi Scholar holds biomedical journal abstracts, not every publication." It didn't count. Check the identifier, or look the paper up at doi.org or PubMed.

**The daily limit.** This one wasn't run, because it needs the day's searches used up. When it happens, an MCP tool answers with a message such as "You've used today's 20 free RBAi Scholar searches" that says when they come back, and REST answers 429 `quota_exceeded` with a `Retry-After` header. Without a key, the code is `anonymous_limit`. Stop searching, give the user the papers you already have, and tell them the searches come back at 00:00 UTC.
