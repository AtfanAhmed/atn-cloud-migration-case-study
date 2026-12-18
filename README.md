# ATN Cloud Migration Case Study

*This was built during the term as a course project and uploaded to GitHub at the end of the term, so the history here starts with a single upload.*

This is a cloud migration proposal for **ATN**, a telecom equipment supplier. Years of acquisitions and a merger left ATN with about 320 overlapping applications spread across four data centres. We wrote it as a competitive consulting bid for a university Cloud Computing course, with our group, **Group 3**, playing the role of a cloud consulting firm.

> **Class role-play:** This is a university group assignment (Concordia University of Edmonton, Fall 2026). In the simulated bid, our group played **IBM Consulting**. This work is **not** affiliated with, produced by, or endorsed by IBM. ATN is the case-study company from Erl, Puttini and Mahmood (2013), *Cloud Computing: Concepts, Technology & Architecture*. All costs and savings are planning estimates based on the assumptions stated in the report.

📄 **[Read the full report (PDF, 8 pages)](ATN-Cloud-Migration-Report-Group3.pdf)** · 📊 **[View the slide deck (PDF, 19 slides)](ATN-Cloud-Migration-Slides-Group3.pdf)**

## The problem

- **Duplicate systems:** acquisitions and a merger with a European telecom supplier gave ATN several systems doing the same jobs.
- **Complexity stayed:** outsourcing maintenance overseas cut costs, but all the overlapping applications remained.
- **No clear path:** ATN had decided on cloud but felt overwhelmed by vendors and products.
- **Main worries:** keeping control of its data, telecom compliance, and connecting to legacy systems.

## Our proposal

![Our proposal at a glance](images/proposal-at-a-glance.png)

1. **Evaluate the portfolio:** knock-out rules remove duplicates and keep regulated or export-controlled data private. Every remaining application is then scored on eight weighted criteria (business criticality, complexity, data sensitivity, duplication, dependencies, usage, run cost and cloud readiness) and placed into a migration wave.
2. **Assess in detail:** eight weeks of automated discovery, code review and workshops, covering infrastructure, proprietary apps, dependencies, data, security, compliance and contracts.
3. **Design a hybrid cloud:** a private cloud for regulated data and the core ERP, and a public cloud for everything else. SaaS covers email and HR, PaaS on Red Hat OpenShift covers custom apps, and IaaS covers rehosted machines and burst compute.
4. **Fund it in stages:** a business case with a five-year return on investment, net present value (NPV) and a stress test.
5. **Prove it with a pilot:** a 16-week, $0.7M pilot that merges four duplicate product tools into one cloud service. It ends with a go/no-go decision based on nine measurable targets.

![Migration waves](images/migration-waves.png)

## The target architecture

![Target hybrid architecture](images/hybrid-architecture.png)

### Security design

- **Identity:** identity and access management (IAM) with single sign-on and multi-factor authentication
- **Encryption:** data is encrypted at rest and in transit, and **ATN keeps its own keys**
- **Network:** network segmentation with security groups, a web application firewall, and a private link with VPN backup
- **APIs:** an API gateway is the single front door, and cloud apps **never access the ERP database directly**
- **Data rules:** regulated and export-controlled data stays in the private cloud, and EU personal data stays in the EU region (GDPR)
- **Monitoring:** hardened server images, audit monitoring and 24/7 alerts
- **Pilot security gate:** a vulnerability scan and penetration test, with **no high or critical findings left open** before go-live

![Security, integration and scale](images/security-integration-scale.png)

## The business case (proposal estimates)

| Measure | Estimate |
|---|---|
| Yearly run cost | $36.0M → $28.0M (saves $8.0M a year, 22%) |
| One-time investment | $18.7M, including 10% contingency |
| Payback | About 3.5 years |
| Five-year net gain | $11.8M (a 63% return) |
| NPV at 8% | $7.4M |
| Stress test (savings 25% lower) | Payback about 4.1 years, net gain still $5.4M |

![Five-year return on investment](images/five-year-roi.png)

## The pilot plan

![Pilot timeline](images/pilot-timeline.png)

## Team

This was a group project by **Group 3** for Cloud Computing (Fall 2026) at Concordia University of Edmonton.

**My part:**
- **Q2, Assessment:** the eight-week discovery plan, what gets checked, the expected challenges and our responses, and the assessment toolkit
- **Q3, Target architecture:** the hybrid cloud design, the architecture diagram, and the security, integration and scalability design
- **Q5, Pilot plan:** the pilot scope, the 16-week timeline, and the tests and success criteria
- **The slide deck:** designing and building all 19 slides

The rest of Group 3 covered Q1 (application evaluation) and Q4 (business case) and handled the Tables.

## Skills shown

Cloud service and deployment models (SaaS, PaaS, IaaS; public, private and hybrid) · migration strategies (rehost, replatform, repurchase, retire, retain) · cloud security architecture · application portfolio assessment · cost modelling (payback, ROI, NPV, stress testing) · pilot and test planning

## License

**All rights reserved.** This was a university group assignment, so it's here to view only. Please don't copy it, reuse any part of it, or submit it as coursework. See [LICENSE](LICENSE).
