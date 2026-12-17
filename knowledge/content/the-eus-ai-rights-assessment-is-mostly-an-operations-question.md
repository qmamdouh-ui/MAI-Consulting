---
slug: the-eus-ai-rights-assessment-is-mostly-an-operations-question
short_slug: fria-template-operations
title: "The EU's AI rights assessment is mostly an operations question"
summary: 'The draft EU template for the fundamental rights impact assessment asks four questions only service managers can answer: Use, People, Override and Remedy. Who is in scope, what each section asks and how to start early.'
service: policy
format: Framework
level: Practitioner
date: '2026-12-16'
author: M.A.I. Consulting
series: ai-consulting
tags:
- EUAIAct
- AIGovernance
- FundamentalRights
- PublicSector
- NonProfit
related:
- deployer-is-the-word-that-puts-you-in-scope
- dpia-and-ai-when-an-impact-assessment-is-triggered
- human-in-the-loop-and-where-the-human-actually-adds-value
linkedin_url: https://www.linkedin.com/pulse/eus-ai-rights-assessment-mostly-operations-question-mai4consulting-6uafe/
source_ref: 'LinkedIn-Strategy state/mai-page/published.jsonl line 36 (brief fria-template-operations, AI Consulting edition 50, "LinkedIn Published list shows it published 2026-12-16"); draft content/mai-page/drafts/fria-template-operations.md'
featured: false
---

On 16 November 2026 the European Commission [published a draft template](https://digital-strategy.ec.europa.eu/en/news/commission-seeks-feedback-draft-template-fundamental-rights-impact-assessment-under-ai-act) for the fundamental rights impact assessment (FRIA) that [Article 27 of the EU AI Act](https://artificialintelligenceact.eu/article/27/) requires of certain organisations before they use a high-risk AI system. Four of its seven sections cannot be completed from a legal department: they ask who the system touches, who can overrule it, and what happens on the day it gets something wrong.

The obligation applies from 2 December 2027, and comments on the draft are open until 15 January 2027. The obvious move is to hand it to compliance and draft it near the deadline. *The template shows the FRIA is a description of how a service actually runs, so the work belongs with the people who run it and should start on the systems already in use.*

## Who has to do one

Article 27 applies to deployers, the organisations that use a high-risk system, and only to some of them. The [draft explanatory notice](https://ec.europa.eu/newsroom/dae/redirection/document/135051) lists three groups: bodies governed by public law; private entities providing public services; and deployers that use AI for credit scoring or for risk assessment and pricing in life and health insurance. Systems used for critical infrastructure (Annex III, point 2) are exempt.

The second group is where many mission-driven organisations sit. The notice quotes the examples in Recital 96 of the Act, "education, healthcare, social services, housing [and the] administration of justice", and reads them as examples rather than a closed list, so other providers of services "of public nature" may also be covered. Whether a given charity or foundation falls in that group is a legal question the notice leaves open, and each organisation needs its own legal view on it.

The duty attaches to who the deployer is, then to what the system does. A private provider of social services that screens job applicants with an AI tool is using an Annex III system (recruitment) as an entity providing public services, so on the notice's reading the screening tool needs a FRIA, even though it has nothing to do with the service itself.

## What the template asks

The draft runs to seven sections and states that it gives the Commission services' preliminary views, so the questions may change before adoption. Section 1 records the organisation, a responsible person by name and job title, and whether the assessment relies on one the provider already carried out. Section 4 is the risk assessment proper: for each risk of harm, the rights it affects, the groups it falls on, and likelihood and severity rated low, medium or high. Data protection risks can be cross-referenced to an existing data protection impact assessment (DPIA). Section 7 is a synthesis and a signature.

The other four sections are the ones a lawyer cannot complete alone:

- **Use (Section 2).** The intended purpose as the provider defines it, whether your use matches it, the process the system supports, how its outputs "will be used in practice", and how long and how often it runs.
- **People (Section 3).** Which groups are likely to be affected, from a tick list that includes children, older people, persons with disabilities, persons in a vulnerable social or economic situation, and asylum seekers and refugees.
- **Override (Section 5).** Who carries out human oversight, by role, "what authority they have to override, disregard or reverse the system's output", what training and support they have, and where you departed from the provider's instructions for use, with the reason.
- **Remedy (Section 6).** How you detect that a risk has materialised, when you would suspend the system, how you report to the provider, and how complaints are received, processed and answered, including "how complainants are informed of the action taken".

We call these four Use, People, Override, Remedy. They are the sections that describe operations, and the risk ratings in Section 4 depend on them: a risk cannot be rated honestly without knowing who is affected and what stops the harm.

> The risk rating is only as good as the answer to who can say no to the system, and whether they ever do.

## Why the operational half is the hard half

Each of the four sections asks for a fact about practice that no policy document contains.

Use asks whether the use is "in line with" the provider's intended purpose. Someone has to read the instructions for use and compare them with what staff do on a busy day, which only the process owner knows.

People asks for named groups. "Service users" does not answer it. A college admissions tool affects applicants in general, and within them applicants with disabilities who need adjustments and applicants whose first language is not the one the tool was tested in.

Override asks for authority as well as a role: whether the person reviewing an output can reverse it without escalation, and what tools help them do it.

Remedy assumes a complaint route that recognises an AI-assisted decision. A procedure that records only the outcome of a complaint cannot show whether a system shaped the decision, so a pattern of complaints about one tool stays invisible.

The draft also makes the assessment a living file. It must cover "every AI system, covering all its purposes of use", and be updated when "the processes concerned, the persons affected, or the version of the system or its underlying model" change. A supplier's model upgrade becomes a reason to revisit the assessment. Public authorities using high-risk systems in most of the Annex III areas must also register a summary of the findings in the public EU database, so their description of oversight and complaint routes will be open to anyone.

## An illustrative case

A vocational training provider, delivering publicly funded courses, uses an AI tool to rank applications for oversubscribed places. Admission to education is an Annex III use. The compliance officer can fill Section 1 and cross-reference the DPIA in Section 4. The rest needs the admissions manager. Use: the tool ranks; does a person decide, or does the ranking become the decision when the intake deadline is close? People: applicants with incomplete school records, and refugees whose qualifications are hard to map. Override: can the admissions officer admit someone ranked below the cut-off without the director's approval? Remedy: when a rejected applicant appeals, does the appeal form ask whether the ranking was used? If the answers do not exist, the assessment cannot be written, and that finding is worth having a year early.

## What to do this week

1. **List candidates.** Identify AI systems you use, or plan to use by December 2027, in the Annex III areas: education, employment, access to essential services and benefits, and the others the template lists.
2. **Get a scope opinion.** Ask your legal adviser whether your organisation is a body governed by public law or a private entity providing public services, in writing.
3. **Run the four sections on one system.** Take the draft template and have the process owner, not the compliance officer, answer Sections 2, 3, 5 and 6. Record what could not be answered.
4. **Ask the supplier.** Request the provider's own impact assessment and the instructions for use. The notice says providers are "not obliged to share", so the request is also a test of the supplier.
5. **Comment before 15 January.** If a question does not fit how your service works, the Commission's [public feedback survey](https://ec.europa.eu/eusurvey/runner/FRIAconsultation) is open until then.

## The bottom line

The template splits the FRIA into a legal frame and an operational core, and the core is the part that will be hard to write. **Start the assessment with the people who run the service, on a system you already use, and treat every question they cannot answer as the first finding.**

## Questions for your next leadership meeting

- Which of our AI systems, current or planned, fall in an Annex III area, and has anyone checked whether we are in scope of Article 27?
- For our highest-stakes system, who can reverse its output today, and do they need anyone's permission?
- Would our complaints procedure show us if a pattern of complaints traced back to an AI tool?
