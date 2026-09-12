# NovaMart Rewards: Salesforce Customer Loyalty Platform

This portfolio case study presents a Salesforce customer-loyalty platform for an omnichannel retailer. The solution brings member profiles, transactions, points, tiers, rewards, redemptions, self-service, and management reporting into one connected operating model, built with declarative Salesforce tools rather than Apex code.

**[View the live case study](https://glorthur.github.io/novamart-salesforce-portfolio/)**

## The business problem

The NovaMart scenario describes a retailer with 25 stores, an established e-commerce channel, and $50 million in annual revenue. Despite this growth, customer churn has risen from 15% to 18%, repeat purchasing has declined, and customer information remains fragmented across point-of-sale, e-commerce, and email systems. The business has no structured loyalty programme through which it can reward repeat customers or give staff a complete view of member activity.

These figures form part of the case-study brief rather than results measured from a live client. The implementation responds to the underlying operational problem: customer engagement cannot be managed consistently when identity, transaction history, rewards, and service processes sit in separate systems.

## Solution overview

NovaMart Rewards was designed in Salesforce Developer Edition around six related custom objects:

- **Tier** defines qualification thresholds, points multipliers, and member benefits.
- **Member** connects the loyalty profile to a Salesforce Contact and tracks balances, status, and tier progress.
- **Transaction** records purchases and returns that affect a member's points.
- **Points Ledger** provides an audit trail for points earned, redeemed, adjusted, or expired.
- **Reward** stores the catalogue, points cost, eligibility requirements, and available inventory.
- **Redemption** records the member's selection and controls fulfilment.

This model supports the full loyalty lifecycle, from enrolment and points earning to tier progression, reward redemption, expiry, and management reporting.

## Loyalty tiers

The programme uses four tiers, with higher levels earning points at a faster rate.

| Tier | Annual points required | Points multiplier |
| --- | ---: | ---: |
| Bronze | 0 | 1.0x |
| Silver | 500 | 1.25x |
| Gold | 2,000 | 1.5x |
| Platinum | 5,000 | 2.0x |

Formula fields show each member's next tier and the remaining points required to reach it. When annual points cross a threshold, a record-triggered flow identifies the highest qualifying tier, updates the member record, and sends the appropriate notification.

## Key features

### Automated points calculation

A record-triggered flow processes purchases and returns using the member's tier multiplier and any applicable bonus multiplier. It updates the current balance, lifetime points, annual points, and last activity date, while recording the movement in the points ledger.

### Reward eligibility and redemption

The rewards catalogue includes store credits, discounts, perks, and experiences. Validation rules prevent a redemption when the member has insufficient points or does not meet the minimum tier requirement. The redemption flow then deducts the points, creates the ledger entry, and reduces reward inventory where necessary.

### Member self-service

An Experience Cloud portal allows members to review their balance, current tier, progress towards the next tier, transaction history, and available rewards. A screen flow guides the member through reward selection and confirmation without requiring staff to process the request manually.

### Scheduled lifecycle management

Scheduled flows support monthly expiry warnings, daily points expiration, and annual tier evaluation. These processes reduce manual administration and create a consistent way to manage time-sensitive loyalty rules.

### Data quality and duplicate prevention

Validation rules protect required values and prevent invalid balances or redemptions. Duplicate controls also enforce a one-to-one relationship between a Contact and a Member profile, reducing the risk of split balances and conflicting customer records.

### Security and access

Member records are private by default. Permission sets distinguish loyalty administrators from store associates, while portal users receive restricted access through a customer profile and sharing rules that expose only their own membership information.

### Executive reporting

The NovaMart Loyalty Dashboard combines active members by tier, redemptions by category, member distribution by store, the highest-value members by lifetime points, and the balance between points earned and redeemed. This gives management a single view of participation, reward activity, and the programme's outstanding points position.

## Process flow

```text
Contact -> loyalty enrolment -> member profile -> Bronze starting tier

Purchase or return -> points calculation -> member balance -> points ledger
                                      -> tier review -> upgrade when eligible

Member portal -> reward selection -> eligibility checks -> redemption
                                      -> points deduction and inventory update
```

## Technology and configuration

- Salesforce Platform
- Salesforce Experience Cloud
- Custom Objects and Relationships
- Record-Triggered Flows
- Scheduled Flows
- Screen Flows
- Formula Fields
- Validation Rules
- Duplicate Rules
- Permission Sets and Sharing Rules
- Custom Report Types
- Reports and Dashboards

## Documentation

- [Solution Design Document](Solution_Design.html)
- [Live project walkthrough](https://glorthur.github.io/novamart-salesforce-portfolio/)

The solution-design document explains the object model, relationships, validation rules, automation, portal structure, security controls, reports, and proposed future enhancements.

## Repository structure

```text
index.html            Published project case study and demonstrations
Solution_Design.html  Architecture and configuration documentation
README.md             Project overview
```

## Implementation boundary

This repository documents a portfolio implementation built in Salesforce Developer Edition. It contains no production customer data and does not provide deployable Salesforce metadata. The proposed POS integration, mobile application, Marketing Cloud journeys, predictive analytics, and referral programme remain future enhancements rather than completed features.

## Author

**Gloria Arthur**  
Data analysis, CRM operations, process automation, and people operations  
[Portfolio](https://glorthur.github.io/) | [GitHub](https://github.com/Glorthur)
