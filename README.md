# Risk Assessment for Meridian Hospital 



## Overview
This Assessment contains a comprehensive risk assessment for the Meridian Hospital environment, The goal is to identify critical vulnerabilities within system Operations, patient data, and medical infrastructure, quantify the business risks, and provide actionable remediation strategies to ensure regulatory compliance and safeguard patient health data.  Documenting identified risks, their severity levels, the Likelihood levels, mitigation strategies, and monitoring approaches.

---

## Table of Contents
1. [Executive Summary](#executive-summary)
2. [Risk Categories](https://docs.google.com/spreadsheets/d/1QenypRRcyPuSUknEnXrIuahUe4sslVEYlmRCji9fYgU/edit?usp=sharing)
3. [Risk Matrix](https://docs.google.com/spreadsheets/d/1QenypRRcyPuSUknEnXrIuahUe4sslVEYlmRCji9fYgU/edit?usp=sharing)
4. [Detailed Risk Analysis](https://docs.google.com/spreadsheets/d/1QenypRRcyPuSUknEnXrIuahUe4sslVEYlmRCji9fYgU/edit?usp=sharing)
5. [Key finding](http:key-Findings) 
6. [Monitoring & Review](#monitoring--review)

---

## Executive Summary

**Date:** July 15, 2026  
**Organization:** Meridian Hospital  
**Assessment Type:** Comprehensive Risk Assessment  
**Status:** In Progress

### Purpose
This risk assessment identifies, analyzes, and evaluates potential risks to Meridian Hospital operations, including clinical, operational, financial, and security risks to people, Process and Technology.


## Scope 
This Assessment covers the hypothetical Meridian hospital environment and all it's 4 branches, it entails both Internal and external network, business Risk, finanacial Risk, compliance risk, operational risk, and patient safety risk 

---


## Risk Categories

The following risk categories have been identified:

- **Cyber Risks** - Patient safety, medical errors, adverse events
- **Operational Risks** - Process failures, system downtime, resource constraints
- **Financial Risks** - Budget overruns, revenue loss, cost management
- **Security Risks** - Data breaches, unauthorized access, cybersecurity threats
- **Compliance Risks** - Regulatory violations, accreditation issues, legal liability

---



---

## Detailed Risk Analysis

### 1. Cyber Risks

#### Risk ID: CR-001
**Title:** Internet Of Things Risk  
**Description:**   there is a risk that malicious actors could exploit Unpatched Medical IoT devices on the same network as patience record leading to unauthorized access into PHI and regulatory fines  
**Impact:** major  
**Probability:** Likely  
**Risk Level:** High  
**Mitigation:** Implement network segmentation, establish IoT patching policy, engage vendor for firmware updates 



---

### 2. Compliance Risks

#### Risk ID: OR-002
**Title:** Inconnsistent or Missing password policy  
**Description:** there is a risk that disgruntle employee or malecious actor can exploit the weak passwords on some systems with inconsistent password policy/ no MFA. and obtailn access to PHI data since there is no network segmentation, leading to data thieft, audit failure, regulatory fine and reputational damage.
**Impact:** catastrophic  
**Probability:** likely 
**Risk Level:** critical
**Mitigation:** immediately, design a unified password policy with MFA covering (IAM) for all Meridian brances mapping to (SOC 2, ISO 27001, NIST CSF, etc.) enforce single-sign-on (SSO) policy.



---

### 3. Operational Risk 

#### Risk ID: OR-003
**Title:** No Incident Responds Policy  
**Description:** there is a Risk that a Natural desaster could hit any Meridian branches and the absence of an Incident resonds plan will limit them from business continuity and responding accordingly.
**Impact:** Mjor  
**Probability:** Rare
**Risk Level:** Low
**Mitigation:** develope, test, and deploy a unified Incident Responds Plan (IRP) accross all four Hospitals for breach and assign accountability with risk owner.


---

### 4. Cyber Risks

#### Risk ID: CR-004
**Title:** Single-Sign-on and No MFA
**Description:** there is a Risk that a malecious actor could gain unauthorised access to Hospital devices including EHR, billing system, and backup infrastructure. As the systes are lacking (PAM) and MFA even on previleged account. 
**Impact:**   Major 
**Probability:** Likely
**Risk Level:** Critical  
**Mitigation:** impliment mandatory MFA for all administrative and privileged accounts accross all Hospital. privileged access policy (PAM)  and deploy active directory to manage all access.


---

### 5. Compliance Risks

#### Risk ID: CR-005
**Title:** Paper based consent form 
**Description:** here is a risk that malicious actor or unauthorized staff could exploit the ineffective Paper based consent form stored in unlocked filing cabinets with no access logs used by the newly acquired branch of Meridian Hospital. 
**Impact:** Major
**Probability:** Unlikely
**Risk Level:** Medium   
**Mitigation:** impliment an eConsent (electronic informed consent) form and enforce electronic key card doors with access log and active CCTV monitoring. 



---

## Mitigation Strategies

### Immediate Actions (Next 30 Days)
1. Form Risk Management Committee
2. Conduct security audit
3. Review incident reports from past year
4. Communicate risks to key stakeholders and Risk Owners. 

### Short-term Actions (30-90 Days)
1. Implement staff training programs
2. Upgrade security systems where identified
3. Establish monitoring protocols
4. Create incident response procedures

### Long-term Actions (90+ Days)
1. System modernization initiatives
2. Culture and process improvements
3. Continuous monitoring and assessment
4. Regular risk review cycles

---

## Monitoring & Review

### Review Schedule
- **Monthly:** Risk status updates
- **Quarterly:** Full risk assessment review / Testing
- **Annually:** Comprehensive reassessment



### Risk threshold 

using the RAG theory 

| Level | Threshold | Action |
|-------|-----------|--------|
| Red 🔴 | High **15 - 25:** | Immediate remediation required|
| Amber 🟡 | Medium **6 - 14:** | Remediation scheduled within 60-90 days |
| Green 🟢 | Low **1 - 5:** | Accept and monitor |




---

## Key Findings: 

Summary of the biggest threats you found: 
2 Critical risks identified regarding Inconsistent password policy/ No MFA and no priviledged account management on Admin account.
1 high risk identified regarding unpatched Legacy systems. 
1 Low Risk accepted regarding paper based consent form.



## Complete Risk Register Data
The full granular analysis, including threat scenarios, specific asset owners, and residual risk calculation method is documented in the spreadsheet.

 **[Click here to view/download the full Excel Risk Register](https://docs.google.com/spreadsheets/d/1QenypRRcyPuSUknEnXrIuahUe4sslVEYlmRCji9fYgU/edit?usp=sharing))** 



 ---



 

## Appendices

### Appendix A: Risk Assessment Team
- Risk Manager
- Clinical Director
- IT Security Officer
- Operations Manager
- Chief Medical Officer (CMO) 
- Compliance Officer

### Appendix B: Resources & References
- HIPAA Compliance Framework
- Joint Commission Standards
- ISO 27001 Security Standards
- Hospital Safety Guidelines

---

**Last Updated:** July 15, 2026  
**Next Review Date:** October 8, 2026  
**Document Status:** Draft
