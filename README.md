# Data-Driven-Analysis-of-ITSM-Incident-Management-Processes

Overview

Incident Management is a critical IT Service Management (ITSM) process aimed at restoring services quickly while minimizing business impact. However, operational inefficiencies such as repeated reassignments, incident reopens, and SLA breaches are common in real-world environments.

This project performs an in-depth analysis of an ITSM Incident Management event log using Microsoft SQL Server to understand how the process performs in practice. Instead of relying on high-level metrics, the analysis examines event-level data to identify delays, quality issues, and early warning signals that indicate potential SLA failures.

Objectives

The key objectives of this analysis are to:

Assess overall SLA compliance and resolution performance

Measure resolution time patterns and variability

Identify root causes of delays such as reassignment and reopen behavior

Evaluate the role of knowledge base usage in incident resolution

Detect early warning indicators that predict long resolution times

Provide data-driven recommendations for process improvement

Dataset Description

Source: ServiceNow Incident Management event log

Total events: ~141,000

Total unique incidents: ~25,000

Data type: Sequential event log (multiple events per incident)

Status: Anonymized enterprise data (not shared)

Each record represents an event in the lifecycle of an incident (opened, assigned, resolved, reopened, closed), allowing for detailed process-level analysis.

Raw data is not included in this repository due to confidentiality constraints. The full analytical logic and methodology are documented through SQL scripts and results.

Tools & Technologies

Database: Microsoft SQL Server

Language: SQL

Analysis Type: Descriptive and diagnostic analytics

Documentation: PDF report and query outputs

Analysis Approach

The analysis follows a structured workflow:

Data Validation and Preparation

Event and incident counts

Missing value checks

Timestamp validation

Creation of a clean analytical view

Performance Analysis

SLA compliance evaluation

Average and distribution of resolution times

Priority vs resolution behavior

Root Cause Analysis

Impact of reassignment count on resolution time

Effect of incident reopens on delays

Team, category, and location-level performance

Preventive Analysis

Knowledge base usage patterns

Early reassignment as an early warning signal for SLA risk

Insight Generation and Recommendations

Identification of systemic process weaknesses

Suggestions for proactive incident management

Key Insights

SLA breaches are recurring and indicate structural process issues rather than isolated failures.

Resolution times show high variability, with many incidents extending beyond acceptable thresholds.

Reassignments significantly increase resolution time and act as a leading indicator of delay.

Reopened incidents highlight resolution quality issues, not just speed problems.

Knowledge usage is associated with more complex incidents and supports structured resolution.

Early reassignment behavior can be used as an effective early warning signal for SLA risk.

Recommendations

Strengthen first-contact resolution through improved categorization and ownership clarity.

Introduce reassignment-based early warning alerts to enable proactive intervention.

Reduce reopen rates by emphasizing resolution quality and permanent fixes.

Promote earlier and more consistent use of knowledge articles.

Shift from reactive reporting to preventive, indicator-driven incident management.
