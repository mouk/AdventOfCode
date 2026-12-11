# AWS S3 1 TB Storage Pricing - Germany Region

## Summary

**Total monthly cost for storing 1 TB of data in Amazon S3 (eu-central-1): $23.00 USD**

## Pricing Details

| Parameter             | Value                  |
|-----------------------|------------------------|
| **Storage class**     | S3 Standard            |
| **Region ID**         | eu-central-1 (Frankfurt) |
| **Data size**         | 1 TB (1,000 GB)      |
| **Rate**              | $0.023 per GB/month   |
| **Total cost**        | **$23.00 USD/month**  |
| **Calculation date**  | 2025-01-01            |

## Calculation

```
1 TB = 1,000 GB
Cost per GB = $0.023 (S3 Standard in eu-central-1)
Total = 1,000 × $0.023 = $23.00 USD per month
```

## Assumptions

1. **Storage class**: S3 Standard — the default general-purpose storage class, suitable for frequently accessed data. This is the most common choice for workloads requiring low latency and high throughput. Other classes (e.g., S3 Intelligent-Tiering, S3 Standard-IA, S3 One Zone-IA) have different per-GB rates.

2. **Region**: eu-central-1 (Frankfurt, Germany). AWS offers another German region, eu-south-1 (Milan) and eu-north-1 (Stockholm), but eu-central-1 is the primary Germany region for S3. Pricing may vary across regions.

3. **Billing granularity**: AWS bills S3 in 1 GB increments. No minimum charge applies beyond actual storage consumed.

4. **Pricing date**: All costs are based on the standard on-demand rate as of 2025-01-01. Actual costs may differ depending on current pricing at time of use.

## Official AWS Pricing Source

- [AWS S3 Pricing — EU (Frankfurt)](https://aws.amazon.com/s3/pricing/?nc1=h_ls#/EU_Frankfurt_History)
  - Use the [AWS Pricing Calculator](https://calculator.s3.amazonaws.com/calculation.html#/) for up-to-date estimates.
- [S3 Storage Classes Overview](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-steps.html)

> **Note**: AWS pricing changes periodically. Always verify current rates via the links above before making cost decisions.
