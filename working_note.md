# Working note: Week 1 data foundation

**Repository:** https://github.com/reaganotienoO/Data-science-job-postings-analysis/tree/main

I worked with 12,217 LinkedIn job postings first seen between 12 and 17 January 2024, 84% of them in the US. Structurally the data is clean: no duplicate links and one missing location. But it is a six-day snapshot (40% arrived on one day), so it cannot show trends over time.

My biggest surprise was relevance. Only 58% of postings match a core data role family. The rest include database administrators, data-centre technicians and medical lab scientists, because the scraper searched 711 different job positions, not just data science. Any count has to be filtered by role first. Among real data roles, analysts (2,180) and data engineers (1,898) outnumber data scientists (921).

The second surprise was seniority. Only 2.7% of titles signal a junior or entry-level role, and about half are Senior or above. The source `job_level` column has just two values and labels 89% of postings "Mid senior", so I derived seniority from titles instead. Also, 99.8% of postings are onsite, which looks like a scraper default rather than the real market, so I will not draw remote-work conclusions.

Still open: skills findings are pending because the skills file was not part of my download. For Week 3 I will filter to core data roles, handle reposts carefully, and add skills before claiming what employers want.
