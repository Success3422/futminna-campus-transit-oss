# Business Model

Student: Haruna Ajogu Success
Matric number: 2024/1/97110SW

This document compares two ways to sustain FUTMINNA Campus Transit OSS: an open-core model and a managed Software as a Service (SaaS) model.

## Customer

The main customer is the university transport unit or another campus transport operator that needs to publish routes, stops and schedules. Students and staff are the users of the service, but they are not expected to pay for basic transit information. Other possible customers are other universities and private shuttle operators that want the same system for their own routes.

## Open-core model

In the open-core model, the basic transit system is open source and free to use and self-host. Paid features are added for customers that need more, such as advanced reporting, fleet management tools, priority support and custom integrations.

Revenue comes from licences or subscriptions for the paid features, support contracts, and paid setup or training for institutions.

The customer keeps control of its own hosting and data. This reduces dependence on one provider, but the customer must provide staff or pay for help to install, update and maintain the system.

## Managed SaaS model

In the managed SaaS model, the provider hosts and maintains the system for the customer. The customer pays a recurring subscription, for example per institution or per vehicle, and accesses the system over the internet.

Revenue comes from the subscription, setup fees, and optional support or customisation work.

This is easier for the customer because hosting, updates, backups and security are handled by the provider. The risk is greater dependence on the provider for access to the system and its data.

## Comparison

| Area | Open-core | Managed SaaS |
| --- | --- | --- |
| Basic system | Open source and self-hosted | Hosted by the provider |
| Main revenue | Paid features, support, setup and training | Recurring subscription and setup fees |
| Customer effort | Higher, because the customer hosts and maintains it | Lower, because the provider maintains it |
| Provider costs | Development, support and documentation | Development, hosting, support, backups and security |
| Lock-in risk | Lower, because the core can be self-hosted | Higher, because the provider runs the system |

## Costs

The main costs are software development and maintenance, hosting and domain fees, data updates for routes and schedules, user support, backups, and security updates. Under managed SaaS, hosting and support costs are continuous and must be covered by subscription income. Under open-core, more of the hosting cost is carried by each customer.

## Lock-in safeguards

To protect customers from lock-in under either model:

- Keep the core system open source so it can be self-hosted.
- Allow full export of routes, stops, schedules and user data in open formats such as CSV and JSON.
- Use documented open APIs instead of closed interfaces.
- Avoid storing customer data only in proprietary formats.
- State in the contract that the customer owns its data and can receive a complete export when the contract ends.
- Give reasonable notice before price or service changes.

## Conclusion

Managed SaaS is the simpler option for a campus transport operator that does not have technical staff, because the provider handles hosting and maintenance for a subscription. Open-core gives the customer more control and less lock-in, but needs more technical effort. A practical approach is to keep the core open source and offer managed hosting as the paid service, with the lock-in safeguards above written into the agreement.

## Intellectual property and community trust

The core code stays open source under a clear licence, so universities can inspect, use and self-host it. Paid open-core features and managed hosting are sold as services and support, not by taking the community core closed. Contributor terms, the code of conduct and public issue and pull request records keep decisions visible. This protects the project name and paid work while keeping trust with students, staff and other universities that contribute routes, corrections and code.
