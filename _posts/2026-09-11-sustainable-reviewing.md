---
layout: post
title: ACL sustainable reviewing policy
permalink: /sustainable-reviewing-2026
---

{% include admonition.html type="warning" title="Work in progress!" body="⚠️ This policy is new, and ARR is still working out the implementation details. We also receive a lot of questions. We will be posting any relevant clarifications and FAQ here and in the <a href='https://aclrollingreview.org/qualifications'>qualifications page</a>." %}

In light of challenges with unsustainable rate of submissions at EMNLP'26, ACL Peer Review Standing Committee has developed a proposal for a sustainable reviewing policy. It has now been approved by ACL exec team, and it will apply for submissions to ACL Rolling Review (ARR) starting from October 2026.

**TLDR:** ARR faces a reviewing crisis: submissions are growing far faster than reviewer capacity. 38% of the ~17K May 2026 submissions came from authors with no available publication record, and there are cases of outright spam, for which we so far had no established protocols.

**The proposal:** Cap reviewed submissions to available reviewer capacity. Each submission must "pay" for itself by providing a qualified service contributor (reviewer or chair), who must vouch that the submission is ready for consideration for acceptance at a top-tier conference. The service contributor thereby also plays the role of paper *nominator* in the sense of [Church et al. (2025)](https://aclanthology.org/2025.coling-main.242/): in order to offset the reviewing load imposed by the nomination, nominators agree to review five papers (or meta-review 8 papers) for each paper they nominate. Submissions without service capacity go into a lottery for whatever spare capacity remains. Service from qualified contributors counts towards the venue capacity, and a mentorship system will be built up for those not qualified yet. If a qualified service contributor is not available among the authors, non-author designated contributors can be listed, who must likewise vouch for the quality of the work (i.e., non-author service contributors also play the role of paper nominators).  Measures for system abuse will be implemented. For example, accounts that systematically submit or endorse low-quality work, and accounts that misuse the system in other ways, will be penalized or even banned. Additionally, per-author quotas are introduced, where authors are capped at 20 total submissions and 5 first-author (including shared first-author) submissions per cycle.

**Offsetting measures:** To keep things as inclusive as possible, reviewer qualification criteria are being broadened (already implemented in Aug 2026), with further proposals for a manual application path for those with equivalent experience, a mentor-matching program for newcomers, and a certification path to let experienced secondary reviewers become fully qualified.

Please see the [full policy proposal](https://www.aclweb.org/portal/sites/default/files/ACL%20sustainable%20reviewing%20policy_2026.pdf) for more details.

The new reviewer qualifications, capping of reviewing to available capacity, AND requirements for all authors to have completed OpenReview profiles including ORCiD come into effect immediately, and will apply to submissions to NAACL and COLING 2026 (ARR submission deadline: October 12). 

We advise the following steps for those who are planning to make a submission for NAACL/COLING:

1. The designated service contributor, as a paper nominator, will need to vouch that **the submission is at the expected quality level: ready for consideration for acceptance at a top-tier conference**,  with sanctions for accounts that systematically submit or endorse low-quality work.  As such, nominators should think carefully about whether the paper needs more work before agreeing to contribute service to offset the reviewing load imposed by the paper's submission.
2. **Make sure that ALL co-authors have OpenReview profiles including ORCiD - and, if available, DBLP/ACL Anthology links**. It was previously possible for some co-authors to only be registered by email, but this will no longer be possible. Since it may take a while to coordinate with all authors, we recommend everyone to do this as soon as possible. The OpenReview profiles can be registered and updated before the official submission form opens. 
3. Check the new reviewer qualifications, and decide who will serve as the designated service contributor. **One qualified individual can serve on maximum two submissions** (per ARR cycle, regardless of the commitment venue). Further make sure that this person has a full OpenReview profile with all publications, is qualified to review, and will not be named on more than two submissions. Any submissions with over-committed service contributors will be subset to max capacity randomly. The submissions that do not provide service capacity will enter a lottery, and may be assigned to reviewers or desk rejected based on available capacity. The same applies to the cases where the named service contributor fails to submit the registration form 48h after submission deadline at the latest.
4. Those who are not yet qualified in terms of past publications, but have a stellar record of reviewing or secondary reviewing at ARR, will be able apply for manual verification. Early applications are highly encouraged, close-to-deadline requests for manual verification may not get processed on time.
5. Check the new service obligations: if a designated service contributor has any emergencies, the responsibility to notify about that and to provide a suitable and willing replacement is now on them. Otherwise any submissions they are serving for, and any they co-author, will be desk rejected.
6. Make sure that you are not planning more than 20 submissions, and not more than 5 as a first or joing-first author.

See [this page](https://aclrollingreview.org/qualifications) for the most current ARR service qualifications criteria and instructions for how to check the qualifications.

[ACL Peer Review Standing Committee](https://www.aclweb.org/portal/content/acl-peer-review-standing-committee)

# Frequently Asked Questions

## Could you include \<venue X\> in the qualifications checker?

See [here](https://aclrollingreview.org/qualifications)

## How many papers can a designated contributor support?

As described in the [proposal](https://www.aclweb.org/portal/sites/default/files/ACL%20sustainable%20reviewing%20policy_2026.pdf), the maximum number of submissions per one contributor is 2. This entails max 10 reviews per person, which is already a relatively high service load. However, it is possible for non-authors to be nominated. The authors who need to submit more can leverage their networks to bring in more service contributors, decentralizing the recruitment process. 

## What if my designated service contributor is unavailable for filling the form 48h after deadline? {#availability}

The contributor form becomes available in OpenReview console of the contributor, once a submission naming that contributor is made. This happens even if the submission is not yet final. The submission site normally opens 2 weeks before the deadline. So, you can make a submission with partial details, and have your designated contributor fill in the form at any time before the form deadline (48h after submission deadline).

## Can't you allow one 'free' submission for the new members of the community?

Unfortunately, the data suggests that we cannot. In 38% submissions in EMNLP 2026 that did not contribute service, most authors were submitting only one paper. But this already created a huge overload on others in the service pool, and the community response was very critical. However, lottery does allow us to review as many unsupported submissions as we can do sustainably. If the community steps forward with more volunteer service to support the new members, we will automatically be able to accept more papers for review.

## Does this apply to demo or industry tracks?

No, this is only for the 'main' ARR review cycles. Demo and industry tracks are run separately, and may choose their own approaches.

## Do the service contributors have to be in the same track as the submission? {#track-matching}

Yes. In October 2026 this was not the case, but we found that this led to significant imbalance: we had a lot more experts in certain areas than we could use, while maintaining quality of paper-reviewer matching and ability to evaluate whether submissions are in scope of CL venues. Starting from January 2027, the service contributors who are qualified based on publications outside of the 'main' NLP venues will be limited to submissions within the tracks where they have applicable expertise, determined by the main subject area of the qualifying venue. For example, a reviewer who is qualified on the basis of publications in computer vision venues would be considered qualified for specific tracks (in this case, multimodality and machine learning). They can then serve as a designated contributor if the submission nominating them is in one of those tracks. If the submission in question is in another area, the contributor expertise should match that area. The appropriate track for a given submission can be determined based on its main contribution with the area keywords (see https://aclrollingreview.org/areas). Papers submitted in clearly inappropriate tracks will be desk rejected. The [qualifications checker](/qualifications.md#checker) is now updated to show which tracks a given contributor is qualified for, based on their publication record. 

Q: what happens if I have a mix of publications from different venues? <br/>
A: You need at least 2 qualifying publications in ACL anthology to qualify for all tracks. If you have e.g. 1 ACL submission + 1 or more in a recognized venue from another field, you are considered qualified for that field. If you have only 'external' publications, you are considered qualified for every track in which you have at least 1 qualifying publication. For example, someone with a PhD degree, 1 publication in CVPR and 1 in SIGIR is considered qualified for multimodality and IR tracks. 

Q: Venue X also has work corresponding to other ACL tracks / My non-ACL pubs can show my qualifications for other tracks <br/>
A: We are aware that many of the venues we recognize also publish work relevant to many ARR tracks, and the crude mapping may not do justice to individual cases. However, more fine-grained distinctions would require case-by-case consideration, which we cannot provide at this scale. For example, it is absolutely true that many interpretability papers are published in ICLR/ICML -- but not everyone publishing in those venues can be assumed to know this area, in addition to general machine learning methodology. The current heuristic is a compromise, which allows us to be more inclusive to other communities for at least their main stated area.

Q: What about the special theme track? <br/>
A: The list of tracks relevant to the theme track will be updated for each conference. Those who qualify for these tracks, can also serve as service contributors in the theme track. For January 2027 theme track, the qualifying tracks will be: Machine Learning, Computational Social Science and Cultural Analytics, Ethics, Bias, and Fairness, Multilingualism and Cross-Lingual NLP, Human-Computer Interaction, Linguistic Theories, Cognitive Modeling and Psycholinguistics, Dialogue and Interactive Systems, Discourse and Pragmatics, NLP applications.

## Do resubmissions still need to bring in a service contributor? {#resubmissions}

Yes. Resubmissions still have to be considered by as many people as first-time submissions, and so they still need to bring in a service contributor, or be subject to lottery.

## I am not qualified, but can I sign up as a secondary reviewer?

Currently you cannot sign up in that role, but you can serve as a secondary reviewer, given that a qualified primary reviwer mentors you upon a personal agreement. For example, a qualified author or non-author contributor can mentor a non-qualifed author of the submission they are supporting. This means that the primary reviewer has to vouch for the qualify of the secondary reviewer's reviews, and enter them in the system personally, indicating the contribution of the secondary reviewer. Secondary reviewers now also have read-only access of the submission forum in the author response period, enabling them to monitor whether there were any misunderstandings and let the primary reviewer know when the review should be updated. Instructions for primary reviewers for how to use secondary reviewers are [here](https://aclrollingreview.org/reviewerguidelines#secondary-reviewer).

## Do you have any programs to assist the new authors who could not find a designated contributor?

At present, no. This policy is new and we are still working on implementing the basics right.
