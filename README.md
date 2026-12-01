# portfolio








<details>
  <summary>Read more...

  1. The Opening Scene
Picture a customer at the checkout of an electronics store. In their hands is a brand new iPhone. Just before paying, they reach for a Lightning charging cable and add it to the pile.
It takes two seconds. The cashier doesn't notice, and neither does the business. But multiply that moment by 185,686 orders and it stops being a habit and becomes a pattern worth money.
I wanted to know what those patterns were, how strong they were, and what a business could do with them.
2. The Question Behind the Analysis
Every retailer is sitting on a hidden asset: its receipts. Each order is a small story of what people needed at the same moment. Most businesses count what sells. Far fewer ask what sells together.
That question matters more than ever. Today's businesses face problems that sit right on top of it:
• Shrinking margins. Selling one more item to a customer who is already buying is far cheaper than finding a new customer.
• Wasted marketing spend. Promoting products to people who will never want them burns budget.
• Stock-outs. Running out of a cable that customers always buy with a phone costs the cable sale and sours the phone sale.
• Generic recommendations. Shoppers now expect "you might also need..." suggestions that are actually useful.
Market basket analysis answers all of these by turning raw transaction logs into evidence about customer behaviour.
3. Meet the Three Characters
The analysis rests on three metrics. Think of them as three witnesses, each telling a different part of the story.
Support: "How common is this?" Support is the share of all orders that contain both items. If 1,011 out of 185,686 orders contain an iPhone and a Lightning cable, the support is about 0.54%. It tells us whether a pairing is common enough to matter.
Confidence: "If they buy A, how likely are they to buy B?" Confidence is the probability of buying the second item, given the first. It is directional. "Of iPhone buyers, [X]% also bought a Lightning cable" is a different statement from "Of Lightning cable buyers, [Y]% also bought an iPhone."
Lift: "Is this real, or just popularity?" Lift is the honest witness. Some items appear in so many baskets that they co-occur with everything by chance. Lift compares the pairing against what chance alone would produce. A lift of 1 means no real relationship. Anything well above 1 means the items are pulled together by something real.
Without lift, you can mistake popularity for a relationship. Without confidence, you can't act on direction. Without support, you may chase pairings too rare to matter. Together they tell the whole story.
4. The Discovery: Compatibility Runs the Basket
When I ran the numbers, the strongest pairings were not random. They followed one rule: compatibility.
Pair
Orders together
Support
iPhone + Lightning Charging Cable
1,011
0.54%
Google Phone + USB-C Charging Cable
997
0.54%
iPhone + Wired Headphones
462
0.25%
Google Phone + Wired Headphones
422
0.23%
iPhone + Apple AirPods
373
0.20%
Vareebadd Phone + USB-C Charging Cable
368
0.20%
Google Phone + Bose SoundSport Headphones
228
0.12%
Three things stand out.
The phone decides the cable. iPhones travel with Lightning cables. Google and Vareebadd phones travel with USB-C. Customers are not browsing for cables. They are solving a compatibility problem the moment they buy the phone. Confidence for these pairs is [CONF] and lift is [LIFT], which confirms this is a real attachment and not a coincidence of popular products.
The ecosystem decides the audio. Apple AirPods appear with iPhones, while Bose headphones appear with the Google Phone. Brand loyalty and ecosystem choices show up directly in the baskets.
Wired headphones are a surprise. They pair with both iPhones and Google Phones in large numbers (462 and 422 orders). Wired headphones are not tied to one ecosystem, which makes them a flexible cross-sell for any phone buyer. Their lift of [LIFT] will tell us how strong that pull really is.
What did not matter. The big-ticket items I examined, such as washing machines, laptops and televisions, showed almost no meaningful relationship with each other. People rarely buy a TV and a laptop in the same order. The money is not in the big bundles. It is in the small, predictable add-ons.
5. From Insight to Action
Numbers only matter if they change a decision. Here is what this analysis suggests a business should do.
1.  Bundle by compatibility. Offer an "iPhone + Lightning cable" bundle and a "Google Phone + USB-C cable" bundle at checkout, both online and in store. The demand is already there. The bundle just makes it effortless.
2.  Make recommendations smarter. On a phone product page, recommend only the compatible cable and the matching headphones. A generic "customers also bought" list wastes the most valuable screen space.
3.  Plan inventory in pairs. If [CONF]% of iPhone orders include a Lightning cable, stock levels for the cable should track phone sales. A phone promotion should trigger a cable restock before the campaign launches.
4.  Place products where decisions happen. In stores, put the matching accessories beside the phone display and at the till, not three aisles away.
5.  Target the campaign, not the crowd. Send accessory offers to recent phone buyers whose orders did not include a cable. They are the customers most likely to need one, and the cheapest to convert.
6.  Test before scaling. Run an A/B test of bundle versus no bundle to measure the real uplift in average order value.
The estimated impact: if the bundle lifts the accessory attach rate by even a few percentage points across [N] phone orders, the extra revenue is [ESTIMATE].
6. Beyond the Basket: Where Else This Works
The magic of market basket analysis is that a "basket" can be almost anything: a set of events that happen together. If you can define the basket and the items, the method applies.
Industry
What is the "basket"?
What it can reveal
Retail and e-commerce
An order
Bundles, product placement, recommendations
Banking
A customer's products
Customers with a mortgage who also take insurance, which guides cross-selling and flags customers likely to churn
Healthcare
A patient's diagnoses and prescriptions
Conditions that tend to occur together, supporting earlier screening and detecting risky drug combinations
Telecoms
A subscriber's services
Which add-ons go with which plans, and which service combinations predict cancellation
Streaming and media
A viewer's watch history
Content that is watched together, which powers recommendations and scheduling
Insurance
A policyholder's coverages and claims
Natural policy bundles, and claim patterns that can point to fraud
Hospitality
A guest's stay
Room type, dining and spa combinations that shape packages and upsells
Education
A student's course enrolments
Courses that are taken together, helping design pathways and spot students at risk
Manufacturing
A production run's defects or parts
Faults that occur together, pointing to root causes in the supply chain
Cybersecurity
A session's events and alerts
Event sequences that co-occur before attacks, improving threat detection
The skill I practised on a phone and a cable is the same skill used to find a dangerous drug interaction or an early sign of fraud. The question is always the same: what happens together more often than chance would explain?
7. Limitations and Next Steps
Good analysis is honest about its edges.
• Association is not causation. Customers buy a cable with an iPhone because of compatibility, not because the cable "causes" the phone sale. Interventions should be tested, not assumed.
• Pairs only. I analysed two-item combinations. Three-item rules (phone + cable + case) could reveal richer bundles.
• No time or customer dimension. The data shows what was bought together, not who bought it or when. Seasonality and customer segments could change the picture.
• Thresholds matter. I filtered out very rare pairs. Different minimum support levels would surface different stories.
Next steps:
1.  Extend the analysis to three-item rules using the Apriori or FP-Growth algorithms in Python.
2.  Segment by month and by region to find seasonal bundles.
3.  Build a dashboard in Power BI or Tableau so decision-makers can explore the rules themselves.
4.  Run a live A/B test to measure real revenue uplift.
8. Closing
The most valuable insight in this project was a small one: customers don't just buy products, they buy solutions. The phone is the headline, and the cable is the quiet requirement that completes it. Businesses that see these hidden pairings can serve customers better, stock smarter and spend less to earn more.
The data was sitting in the receipts all along. It just needed someone to ask what sells together.
Appendix: Numbers to Fill In
Once you run the corrected query, replace the placeholders:
Placeholder
Where to find it
[CONF]
confidence column for each pair (iPhone to Lightning, Google Phone to USB-C, etc.)
[LIFT]
lift column for the same pairs. It should now be well above 1
[N]
Number of orders containing a phone
[ESTIMATE]
Phone orders x assumed uplift x average cable price
Order counts (1,011, 997, 462, 422, 373, 368, 228), total orders (185,686) and support percentages are already correct from your original output.
  
  </summary>
  
  Here is the rest of your detailed write-up! Leave a blank line after the <summary> tag if you want to use *Markdown* formatting inside the expanded section.
</details>
## Projects

## Market Basket Analysis:The Cable Behind the Phone
A market basket analysis story: what 185,686 orders revealed about the things customers buy together
## Tools: MySQL, SQL window functions and CTEs


