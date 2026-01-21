# BARK Platform - Database Schema Reference

**Note:** This is a reference schema showing the data structure only. The actual implementation, including indexes, constraints, and business logic, is proprietary.

## Tables Overview

### platform_users
Global user registry for wallet verification

| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER | Primary key |
| twitter_user_id | VARCHAR(50) | Twitter user ID |
| twitter_username | VARCHAR(50) | Twitter handle |
| wallet_address | VARCHAR(100) | Solana wallet |
| is_verified | BOOLEAN | Verification status |
| verified_at | DATETIME | Verification timestamp |
| created_at | DATETIME | Account creation |

### projects
Tokens launched on the platform

| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER | Primary key |
| name | VARCHAR(100) | Project name |
| symbol | VARCHAR(20) | Token symbol |
| token_mint | VARCHAR(100) | Solana token address |
| raid_identifier | VARCHAR(50) | Cashtag or hashtag |
| raid_identifier_type | VARCHAR(20) | "cashtag" or "hashtag" |
| creator_wallet | VARCHAR(100) | Creator's wallet |
| distribution_frequency | VARCHAR(20) | "hourly" or "daily" |
| top_raiders_count | INTEGER | How many get rewarded |
| min_posts_required | INTEGER | Minimum posts to qualify |
| is_active | BOOLEAN | Project status |
| created_at | DATETIME | Launch date |

### project_raiders
Links users to projects they're raiding

| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER | Primary key |
| platform_user_id | INTEGER | Reference to user |
| project_id | INTEGER | Reference to project |
| total_posts | INTEGER | Posts for this project |
| total_rewards_earned | FLOAT | Total SOL earned |
| joined_at | DATETIME | When started raiding |
| last_post_at | DATETIME | Most recent post |

### raid_posts
Individual tweets tracked

| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER | Primary key |
| project_id | INTEGER | Which token |
| platform_user_id | INTEGER | Who posted |
| tweet_id | VARCHAR(50) | Twitter tweet ID |
| text | TEXT | Tweet content |
| likes | INTEGER | Engagement metric |
| retweets | INTEGER | Engagement metric |
| replies | INTEGER | Engagement metric |
| quality_score | FLOAT | Calculated score |
| created_at | DATETIME | Post timestamp |

### distributions
Distribution events

| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER | Primary key |
| project_id | INTEGER | Which token distributed |
| amount | FLOAT | Total SOL distributed |
| num_recipients | INTEGER | How many raiders paid |
| platform_fee | FLOAT | Platform's cut |
| timestamp | DATETIME | Distribution time |

### payouts
Individual payments to raiders

| Column | Type | Description |
|--------|------|-------------|
| id | INTEGER | Primary key |
| distribution_id | INTEGER | Which distribution |
| project_id | INTEGER | Which token |
| platform_user_id | INTEGER | Who received |
| amount | FLOAT | SOL amount |
| quality_score | FLOAT | Their score |
| posts_count | INTEGER | Posts counted |
| transaction_signature | VARCHAR(100) | On-chain tx |
| timestamp | DATETIME | Payment time |

## Relationships

```
platform_users (1) ─────< (many) project_raiders
projects (1) ───────────< (many) project_raiders
projects (1) ───────────< (many) raid_posts
projects (1) ───────────< (many) distributions
distributions (1) ──────< (many) payouts
```

## Notes

- All foreign keys and indexes are defined in the private implementation
- Business logic and validation rules are proprietary
- Actual queries and optimizations are not disclosed
- This schema is for reference and understanding only

---

**For the actual implementation, contact us via GitHub issues.**
