
### 1. Purpose

The purpose of this ODRL profile is to encourage the representation of ToS statements in order to identify potentially abusive terms.

---

### 2. Scope

The scope of this profile is limited to defining an ODRL profile to detect unfair terms. The elements introduced will serve one of the following purposes: (i) to establish classes to address competency questions, such as dispute resolution or limitations of liability; (ii) to provide actions to support the obligations and rights typically outlined in the ToS; (iii) to introduce vocabulary elements to support the ToS restrictions typically provided; and (iv) to define elements and relationships necessary to determine the responsibilities and limitations of the parties involved.

---

### 3. Implementation Language

RDF, RDFS

---

### 4. Intended End-Users

- **SaaS Providers:** person or organisation that makes its services available to customers. 
- **SaaS Customers:** person or organisation that subscribes to or acquires services delivered by a SaaS provider.

---

### 5. Intended Uses

- **Use 1:** Definition of the set of responsibilities defined in the ToS to perform analysis operations. 
- **Use 2:** Request obligation, permission and prohibitions from each party.
- **Use 3:** Identify which statements are potentially unfair, the type and the responsible party.

---

### 6. Ontology Requirements

#### a. Non-Functional Requirements

- **NFR 1:** 

#### b. Functional Requirements:

**CQG1. Potentially abusive Arbitration terms**

- CQ1. In the event of a dispute, is arbitration the only option of the customer?
- CQ2. Must the arbitration term require the customer to pursue arbitration before initiating litigation?
- CQ3. Must the customer engage in arbitration in another country?
- CQ4. May the provider refuse to ensure that the arbitration process is governed by a specific law, leaving it solely at the discretion of the arbitrator?

**CQG2. Potentially abusive Governing Law terms**

- CQ5. May the provider require the governing law to be fixed (e.g., US federal law) and different from the consumer's country of residence?

**CQG3. Potentially abusive Content Removal**

- CQ6. May the service provider remove the customer's content?
- CQ7. Must the service provider specify reasons for content removal in the contract?
- CQ8. May the service provider exercise full discretion to remove the customer's content without providing reasons?
- CQ9. Must the service provider give prior notice to the customer before removing content?
- CQ10. May the customer retrieve their content before the service provider removes it?

**CQG4. Potentially abusive Contract by Using**

- CQ11. In what ways must the customer provide consent to the terms of a contract?
- CQ12. Must the customer be legally bound by the terms solely by using the provider's service?

**CQG5. Potentially abusive Jurisdictions**

- CQ13. Does the provider specify the jurisdiction in the contract for dispute resolution?
- CQ14. Must the customer resolve disputes in a different city, state, or country from their residence as required by the jurisdiction term?

**CQG6. Potentially abusive Limitation of Liability**

- CQ15. Is the provider exempt from liability for damage or loss?
- CQ16. Is the provider exempt from liability for damages caused by malware or malicious software?
- CQ17. Is the provider exempt from liability by general phrases such as ‘to the maximum degree permitted by law’ in the contract?
- CQ18. Is the provider exempt from liability for gross negligence or wilful damage?

**CQG7. Potentially abusive Unilateral Modification**

- CQ19. May the provider unilaterally modify the contract?
- CQ20. Must the provider give notice before making changes to the contract?
- CQ21. May the customer terminate the contract if they disagree with the provider's changes?

**CQG8. Potentially abusive Unilateral Termination**

- CQ22. Can the provider terminate the contract unilaterally? 
- CQ23. Must the provider specific reasons be given or is termination without cause permissible?
- CQ24. Must the provider give notice to the customer before termination of the contract?

---

### 7. Pre-Glossary of Terms

#### a. Terms from Competency Questions + Frequency

| Term               | Frequency |
|--------------------|-----------|
| Dispute Resolution | 3         |
| Arbitration        | 5         |
| Litigation         | 1         |
| Law                | 5         |
| Country            | 4         |
| Remove             | 3         |
| Reason             | 3         |
| Notice             | 3         |
| Retrieve/download  | 1         |
| Consent            | 1         |
| By using           | 1         |
| Terms              | 2         |
| Jurisdiction       | 2         |
| Contract           | 9         |
| Liability          | 4         |
| Damage             | 3         |
| Provider           | 19        |
| Customer           | 12        |
| Modify             | 3         |
| Terminate          | 4         |
| Modify             | 3         |
| Cause/Justification| 1         |

---

### 8. Non-Ontological Resources

- [Loss](https://link.springer.com/article/10.1007/s10603-015-9303-7)
- [CLAUDETTE](https://link.springer.com/article/10.1007/s10506-019-09243-2)
- [UCTD](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex%3A31993L0013)

---
### 9. Ontological Resources

- [odrl-model](https://www.w3.org/TR/odrl-model/)
- [odrl-vocab](https://www.w3.org/TR/odrl-vocab/)

---

**Label:** `tab:ORSD`
