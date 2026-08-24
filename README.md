**NYC Airbnb Market Analysis**

Interactive Tableau dashboard analyzing Airbnb listing competition and pricing trends across New York City's five boroughs, built to identify the most promising area for a new Airbnb rental investment.

View the live interactive dashboard on Tableau Public → **https://public.tableau.com/shared/4W9QM85PR?:display_count=n&:origin=viz_share_link**

<img width="1373" height="858" alt="Screenshot 2026-08-24 at 3 36 56 AM" src="https://github.com/user-attachments/assets/8590a0fb-53d3-4757-8c96-4db9b8187ea4" />


**Project Overview**

**Goal:** Narrow down which NYC borough (and neighborhood) offers the best balance of investment opportunity and manageable competition for a new Airbnb host.

**Key questions:**

Which boroughs have the most listing competition?
How does pricing differ between short-term and long-term stays?
Which room types and neighborhoods command the highest nightly rates?
Where is the strongest opportunity for a new investor?

**Tools used:** Tableau, Excel/Python for data cleaning, NYC Airbnb listings dataset (five boroughs)

**Key Findings**

1. Manhattan and Brooklyn have the highest competition. Manhattan leads with 25,076 entire-home listings, followed by Brooklyn (19,606). Queens, the Bronx, and Staten Island have far fewer listings, meaning less competition but also less established demand.

2. Queens commands the highest long-term pricing. Long-term (30+ day) stays in Queens have a median price of $662/night — the highest of any borough — while most other boroughs show little difference between short-term and long-term pricing.

3. Room type pricing in Queens is counterintuitive. Among long-term Queens listings, shared rooms price highest ($751/night), ahead of private rooms ($685) and entire homes ($637). Further investigation showed many "entire home" long-term listings are lease takeovers/subleases priced competitively out of financial pressure — so private or shared rooms avoid that pricing distortion.

4. Neighborhood-level opportunity: Sunnyside and Astoria. Within Queens, Sunnyside ($1,198) and Astoria ($1,184) post the highest median nightly rates for long-term shared-room stays — both in northwest Queens, offering renters a short commute to Manhattan/Brooklyn at a lower cost of entry than those boroughs.

**Recommendation**

Queens is the recommended area for further investment research, particularly for long-term, private or shared-room listings in Sunnyside or Astoria — balancing lower host competition with strong nightly pricing and proximity to Manhattan/Brooklyn demand.

**Caveats / next steps:** This analysis does not yet account for occupancy rates, real estate acquisition costs, or local short-term-rental regulations — recommended next steps before finalizing an investment decision.

**Dashboard Contents**
Borough / Room Type competition chart — listing volume by borough and room type
Long-term vs. short-term pricing comparison — median nightly price by borough and stay length
Median nightly price by room type — Queens long-term stays breakdown
Pricing map — geographic view of median pricing by neighborhood
Median price by neighborhood ranking — top/bottom priced neighborhoods citywide
