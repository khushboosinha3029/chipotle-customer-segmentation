# Who are Chipotle's customers? Segmentation and targeting

An individual marketing analytics assignment for **BANA 205: Foundations of Marketing** (UC Irvine, MS in Business Analytics, Fall 2026).

## The business question

Chipotle competes with many fast-casual restaurants. **Which groups of customers exist, what does each group care about, and which group should Chipotle go after?** This is the classic marketing process of *segmentation, targeting and positioning (STP)*.

## Data

A class survey of quick-service restaurant customers (anonymous, people are identified only by number). Questions covered how they first heard of Chipotle, how often they visit, how much they spend, and how important convenience, variety, price, healthiness, taste and ambience are to them. The analysis uses **313 complete responses**.

## What I did

- **K-means clustering** on what customers say matters to them (convenience, variety, price, health, taste, ambience) and how they plan and spend.
- **Compared 3 vs 4 clusters.** A 4th cluster explained only about 5 points more of the differences between people (26.8% to 31.8%) and created a small group of 57, so I chose **3 segments of about 100 people each**: easier for Chipotle to target.
- **Profiled each segment** on its averages and gave each a name.

## The 3 segments

All three value taste most and mostly first heard of Chipotle through word of mouth.

| Segment | Share | In short |
|---|---|---|
| **Impulsive Value Seekers** | 31% | Care most about price and healthy options; least control over spending |
| **Demanding Disciplined Spenders** | 33% | Youngest group; rate everything as very important but watch spending closely |
| **Easygoing Taste-First Planners** | 36% | Care less about extras, plan ahead, prefer local and healthy food |

## Recommendation

**Target the Easygoing Taste-First Planners.** They are the largest and highest-earning group (about $45K) and already visit Chipotle most often (0.57 visits in 3 months vs about 0.3), yet they rate Chipotle lowest on every attribute, so they have the most room to grow. Their favourite alternatives are In-N-Out and El Pollo Loco; Chipotle can stand out with fresh, locally sourced, customizable meals.

**Marketing mix:**
- **Product:** local, seasonal items to improve variety
- **Price:** value bundles and loyalty rewards (price is their weakest rating)
- **Place:** more order-ahead pickup and catering for convenience
- **Promotion:** a referral program and better storefront visibility (a third first noticed Chipotle walking by); skip billboards

## Files

| File | What it is |
|---|---|
| `Chipotle_relabeled_Khushboo_Sinha.xlsx` | Survey data, variable definitions, k=3 and k=4 clusters, comparison and segment profiles |

## Tools

Excel · k-means clustering
