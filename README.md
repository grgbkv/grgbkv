# Georgy Bykov

I'm a data and business analyst in Prague. I like to build the whole thing: find the data, check it, analyse it and get it to the people who need it. During an internship with Microsoft's Enterprise Partner Solutions team for Central and Eastern Europe and Central Asia, I built SUDigger, which finds startups worth partnering with in 12 countries. I still run it today.

## Projects

### SUDigger

[Repo](https://github.com/grgbkv/sudigger-showcase) · [Interactive walkthrough](https://grgbkv.github.io/sudigger-showcase/)

SUDigger reads company registries, news and job boards every day, checks where each startup is based, and scores how good a partner it would be. It tracks more than 5,400 startups. I built it for the Microsoft team, who used it daily. It now runs in the cloud on Azure, with a live dashboard, and also covers what investors and startup programmes look for.

Between September and November 2026 it picked up funding news for 203 companies, and 98 of them were already on its list. It can't predict who will raise money next. I tested that, and the [results](https://github.com/grgbkv/sudigger-showcase/blob/main/docs/CATCHES.md) are in the repo.

It only re-scores a company when something new happens, so it needs about 5% of the AI calls that re-checking everything would take.

### Financial inclusion, 2011–2024

[Repo](https://github.com/grgbkv/financial-inclusion-findex-2025) · [Paper (PDF)](https://github.com/grgbkv/financial-inclusion-findex-2025/blob/main/04_Paper/findex_2025_working_paper.pdf)

I rebuilt my bachelor's thesis from scratch on World Bank data and found five mistakes in it. Two of them got the direction of a trend wrong. The paper shows how easy these mistakes are to make with this dataset.

Then I had an AI agent run 282 experiments on the same data, under rules I set. It had to write down each test before seeing the answer. In the end, 108 passed, 132 failed, and the rest were exploratory or inconclusive. A second version is now testing cause and effect.

### Smartwatch prices

[Repo](https://github.com/grgbkv/smartwatch-price-analysis)

How much of a smartwatch's price can you explain from its spec sheet? I took 379 listings from Kaggle, with each watch's brand, screen, battery life, water resistance and connectivity. Almost everything was stored as text, so I cleaned it first. Then I compared four models with simply guessing the average price.

An early version looked great. It had an R² of about 0.8, so it seemed to explain 80% of the differences in price. Then I found that one row in five was an exact copy of another. The same watches were in the data the model learned from and in the data I tested it on, so it could remember prices instead of predicting them.

Without the copies, the best model is off by $76 on average. Guessing the average price is off by $121, so the spec sheet does help, but even with the brand included it explains only 20% to 40% of the differences. The clearest pattern is the brand itself: Suunto, Casio and Garmin watches average $450 to $550, while Xiaomi, Amazfit and Realme stay under $200 with broadly similar specs.

## What I'm looking for

I'm looking for a role in data analytics, analytics engineering or applied AI, ideally one that also involves designing cloud systems. Running SUDigger taught me a lot about that side: what should run on a schedule, where to keep the data, and when a paid service isn't worth its cost. I also want to keep building AI agents that check their own work and stay cheap to run.

## Contact

georgybkv@gmail.com, or @grgbkv on Discord, Telegram and Instagram.
