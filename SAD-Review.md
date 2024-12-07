## Step 1: Establish the purpose of the review.

Purposes:

* Review fitness for supporting development  
* Review fitness for identifying architecturally significant requirements  
* Review choice of framework and viewpoint  
* Review fitness for supporting evaluation  

## Step 2: Establish the subject of the review.

Subject: [https://github.com/SENG-350-2024-fall/Group2/wiki/SAD](https://github.com/SENG-350-2024-fall/Group2/wiki/SAD)

## Step 3: Build or adapt the appropriate question set(s).
Questions:

**Supporting Development**

1. Can you identify the full set of implementation units (element to be implemented)?  
2. Can you determine which units require development (and integration and test) resources?  
3.  For each unit requiring development, can you make predictions in terms of the use of development resources, variance, and risk?  
4. Can you determine development dependencies between implementation units?   
5. Can you identify runtime dependencies between units?  
6. Can you lay out a schedule for this development?  
7. Can you lay out a schedule for an architectural prototype?

**Identifying Architecturally Significant Requirements**

8. Are specific architecturally significant requirements (i.e., the sub-set of functional, quality attribute, and business requirements that “shape” the architecture under consideration) identified?   
9. Are there remaining requirements that could come up later and have a significant impact on the architecture? (like names of classes or actors)  
10. Is there a mapping between decisions and requirements?  
11. Does the AD contain the correct data to support traceability from business goals, requirements, and decisions?  
12. Are decisions represented in a clear, unambiguous manner? Is the rationale for key decisions captured?  
13. Are there remaining architectural decisions or impacts (e.g., issues or problems that could come up during deployment, deferred decisions that need to be bound later)?  
14. Do you understand how the AD will identify constraints and implementation responsibilities (e.g., delegated decisions)?

**Supporting Evaluation**

15. Are the business goals the system must satisfy clearly articulated and prioritized?  
16. Is it clear how the business goals determine the requirements? Is there a mapping between business goals and requirements?  
17. What criteria are used to determine whether the architecture is supporting the business goals?  
18. How might the system change over its lifetime of deployment (including retiring the system?  
19. Is the context of the system (or subsystem) clearly defined?  
20. Have the stakeholders and their concerns been clearly defined?  
21. Have the requirements, constraints, standards, and quality assurance policies been clearly defined?

## Step 4: Plan the details of the review.

Details:

* Meet with one stakeholder team per class  
* Present question groups to stakeholders one by one  
* Allow stakeholders to discuss (and ask) what questions or parts of questions mean  
* Discourage stakeholders from sharing their opinions  
* Tell stakeholders that not every question must be answered

## Step 5: Perform review.

### Team 7

| Question | Answer |
| ----- | :---- |
| 1 | Yes |
| 2 | Yes |
| 3 | Probably, maybe not very accurately. |
| 4 | Yes, with the C\&C view. |
| 5 | Yeah |
| 6 | Yes, because we know the dependencies. |
| 7 | Yes, because we know basic components and dependencies. |
| 8 | No, couldn't find |
| 9 | No, couldn't find |
| 10 | No, the page is a stub |
| 11 | No, Architecture background is a stub |
| 12 | Yes |
| 13 | Yes, things in Allocation View that were undecided. |
| 14 | No, missing architectural background |
| 15 | No, section isn't done. |
| 16 | No, the section isn't done. |
| 17 | No |
| 18 | Database Server, and Hosting platform may change |
| 19 | No, Architectural background isn't done |
| 20 | No, |
| 21 | No, Architectural background isn't done |

### Group 11
| Question | Answer |
| ----- | :---- |
| 1 | Yes, the elements to be implemented are clear from the diagrams, and all additionally needed context is provided through additional details labelling diagrams in all three views. |
| 2 | Without inspecting current code, I cannot tell exactly which units currently require development, however while each unit should have at least unit tests and there should be some overall integration testing, the primary focuses for integration testing should be log-in functionality, test user flows on the live website, and the API module. The primary focus for unit testing should be around the API and within each individual module. |
| 3 | N/A |
| 4 | Mostly answered in (2) & (5), yes, they are very clear. |
| 5 | All units will depend on internal APIs, external APIs, and especially the database. |
| 6 | N/A |
| 7 | N/A |
| 8 | N/A |
| 9 | Interaction between different healthcare professionals is not particularly fleshed out, and could have issues or conflicts down the line if not planned for. |
| 10 | N/A |
| 11 | N/A |
| 12 | All decisions made have clear, unambiguous answers, and have the rationale vs picking alternative choices available. |
| 13 | N/A, unless time constraints or a deadline is missed. |
| 14 | N/A |
| 15 | No business goals are clear yet. Some general goals are clear implicitly, however not explicitly written so no comment has been made. |
| 16 |  |
| 17 |  |
| 18 |  |
| 19 |  |
| 20 |  |
| 21 |  |

## Step 6: Analyze and summarize results.

### Summary

Both review groups were able to answer questions related to supporting development. Aside from decisions, Team 7 could not use the AD to identify architecturally significant requirements, due to missing information. Group 11 had a similar response. Neither group could use the document to evaluate the system based on the business goals it must satisfy.

### Analysis

Overall, the current AD supports development well, but new sections should be added to help support evaluation and identify architecturally significant requirements.

The views included in the AD make the document fit for supporting development. While the AD captures decisions made well, it doesn't explicitly identify any requirements that influenced the architecture. New sections would need to be added to use the AD to see how the requirements shape the architecture. New sections would also need to be added to use the AD to evaluate the system against the business goals it must satisfy.