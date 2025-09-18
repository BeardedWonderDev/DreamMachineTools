# Project Brief: Unifi Dream Machine Monitoring Tool

## Executive Summary

**Product Concept:** A Go-based monitoring tool with Wails UI that detects IPSEC VPN tunnel failures on Unifi Dream Machine consoles and automatically remediates them through intelligent SSH-based restart logic.

**Primary Problem:** Network administrators lack automated monitoring and remediation for IPSEC VPN tunnel failures on Unifi Dream Machines, leading to prolonged connectivity outages that disrupt business operations and require manual intervention.

**Target Market:** IT administrators and network operations teams managing Unifi Dream Machine environments with critical VPN tunnels requiring high availability.

**Key Value Proposition:** Intelligent hybrid monitoring (direct log ingestion + heartbeat validation) with business-hours-aware automation policies that prevent false positives while ensuring rapid, context-appropriate remediation of VPN connectivity issues.

## Problem Statement

**Current State and Pain Points:**
Network administrators managing Unifi Dream Machine environments face frequent IPSEC VPN tunnel failures that require manual detection and remediation. Without dedicated SIEM infrastructure, organizations rely on reactive user reports, periodic manual checks, or basic Dream Machine logging that isn't actively monitored, leading to prolonged outages that can persist for hours before discovery.

**Impact of the Problem:**
- **Business Disruption:** VPN failures disconnect remote sites and users, halting critical business operations
- **Operational Overhead:** IT staff must constantly monitor tunnel status and perform manual restarts via SSH
- **Detection Delays:** Without automated log monitoring, failures can persist undetected during off-hours or busy periods
- **Log Analysis Burden:** Dream Machine logs contain relevant failure information, but manual review is time-intensive and reactive
- **False Positive Challenges:** Basic ping monitoring generates excessive alerts due to transient network conditions

**Why Existing Solutions Fall Short:**
- **Generic Network Monitoring:** Tools like PRTG or Nagios lack Dream Machine-specific log ingestion and SSH integration capabilities
- **Missing SIEM Infrastructure:** Most organizations lack dedicated SIEM systems to process and act on Dream Machine logs
- **Simple Ping Monitoring:** Creates false positives from temporary network hiccups rather than actual VPN tunnel failures
- **Manual SSH Management:** Requires specialized knowledge and availability of qualified staff for remediation
- **Disconnected Monitoring:** No integrated solution that combines Dream Machine log analysis with intelligent remediation

**Urgency and Importance:**
Organizations need a purpose-built solution that directly ingests Dream Machine logs, applies intelligent analysis to distinguish real VPN failures from transient issues, and provides automated remediation with business-context awareness. The MVP approach of direct log ingestion addresses the immediate need while establishing a foundation for future SIEM integration and relay capabilities.

## Proposed Solution

**Core Concept and Approach:**
A dedicated Go-based monitoring tool with Wails UI that directly ingests Dream Machine logs, applies intelligent multi-layer validation to detect genuine VPN tunnel failures, and executes context-aware automated remediation through SSH commands. The solution combines real-time log analysis with heartbeat validation to eliminate false positives while providing business-hours-aware automation policies.

**Key Differentiators from Existing Solutions:**
- **Direct Log Ingestion:** Purpose-built to receive and parse Dream Machine logs without requiring SIEM infrastructure
- **Hybrid Validation Architecture:** Combines log-based failure detection with multi-target heartbeat confirmation to prevent false positives
- **Business-Context Automation:** Configurable policies that respect operational hours (manual approval during business hours, automated after hours)
- **Dream Machine Native Integration:** SSH-based remediation specifically designed for Unifi IPSec restart commands and tunnel management

**Why This Solution Will Succeed:**
- **Addresses Root Cause:** Eliminates the detection delay problem by providing real-time log monitoring with intelligent analysis
- **Reduces Operational Burden:** Automates both detection and remediation while maintaining appropriate human oversight
- **Minimizes False Positives:** Multi-layer validation (logs + heartbeat) ensures high confidence before taking remediation action
- **Scalable Foundation:** Direct log ingestion establishes architecture that can later expand to SIEM integration and multi-device relay capabilities

**High-Level Vision:**
The MVP establishes a robust single-device monitoring foundation that organizations can deploy immediately without additional infrastructure requirements. Post-MVP expansion enables SIEM integration, multi-device management, and advanced analytics while maintaining the core intelligent monitoring and remediation capabilities that solve the immediate operational pain points.

## Target Users

### Primary User Segment: IT Administrators & Network Operations Teams

**Demographic/Firmographic Profile:**
- Small to medium businesses (50-500 employees) with distributed office locations or remote work requirements
- Organizations using Unifi Dream Machine as primary network gateway with critical VPN tunnels
- IT teams of 1-5 people managing multiple network locations without dedicated NOC infrastructure
- Industries requiring reliable site-to-site connectivity: retail chains, professional services, healthcare clinics, educational institutions

**Current Behaviors and Workflows:**
- Manually monitor VPN tunnel status through Dream Machine web interface or CLI
- Respond reactively to user reports of connectivity issues
- Perform manual SSH-based troubleshooting and VPN restarts
- Check tunnel status during morning routines or scheduled maintenance windows
- Escalate complex network issues to external IT consultants or vendors

**Specific Needs and Pain Points:**
- Need automated detection of VPN failures without complex SIEM infrastructure investment
- Require business-hours awareness to prevent automated changes during critical operations
- Want reliable monitoring that doesn't generate false alarms from temporary network fluctuations
- Need simplified configuration that doesn't require deep networking expertise
- Require visibility into failure patterns and remediation success rates

**Goals They're Trying to Achieve:**
- Minimize VPN-related business disruptions and user complaints
- Reduce time spent on reactive network troubleshooting
- Improve network reliability without increasing operational complexity
- Maintain appropriate control over automated network changes
- Establish proactive monitoring without requiring additional infrastructure investment

## Goals & Success Metrics

### Business Objectives

- **Reduce VPN-related downtime by 80%** within 6 months of deployment through automated detection and remediation
- **Decrease manual network troubleshooting time by 60%** for IT administrators managing VPN connectivity issues
- **Achieve 95% user satisfaction** with VPN reliability and reduced connectivity complaints
- **Enable 24/7 automated monitoring** without requiring dedicated NOC staff or additional infrastructure investment
- **Establish market presence in SMB network automation** with 100+ active deployments within first year

### User Success Metrics

- **Mean Time to Detection (MTTD)**: Reduce from hours/days to under 5 minutes for VPN tunnel failures
- **Mean Time to Resolution (MTTR)**: Reduce from 30+ minutes to under 10 minutes through automated restart capabilities
- **False Positive Rate**: Maintain under 5% false alarm rate through multi-layer validation (logs + heartbeat)
- **User Adoption**: 90% of deployed organizations actively using automated remediation features within 30 days
- **Configuration Success**: Users can successfully configure monitoring for new VPN tunnels within 15 minutes

### Key Performance Indicators (KPIs)

- **Availability Improvement**: **VPN tunnel uptime** from baseline measurement to 99.5%+ target
- **Operational Efficiency**: **IT ticket volume reduction** of 70% for VPN-related issues
- **Detection Accuracy**: **True positive rate** of 95%+ for VPN failure identification
- **Remediation Success**: **Automated restart success rate** of 90%+ without manual intervention
- **Time to Value**: **Average deployment time** under 4 hours from installation to active monitoring
- **User Engagement**: **Daily active usage** of monitoring dashboard by 80% of deployed users

## MVP Scope

### Core Features (Must Have)

- **Auto-Discovery VPN Tunnels:** Automatically detect and enumerate all configured IPSec VPN tunnels on Dream Machine through SSH commands, applying default monitoring profiles without manual configuration
- **Direct Log Ingestion:** Receive and parse Dream Machine syslog streams in real-time to identify VPN tunnel failure events and state changes
- **Multi-Target Heartbeat Validation:** Configurable ICMP ping monitoring to VPN gateway and remote network targets with intelligent failure threshold detection (consecutive failures OR time-window analysis)
- **SSH-Based Remediation:** Secure SSH connection management with automated VPN restart commands (individual tunnel restart vs system-wide IPSec restart based on failure scope)
- **Business-Hours Automation Policies:** Configurable time-based behavior (manual approval required during business hours, automated restart after hours)
- **Real-Time Status Dashboard:** Wails-based UI showing current tunnel status, recent failures, remediation history, and manual override controls
- **Basic Alerting:** UI notifications and email alerts for failures, successful remediations, and SSH connection issues
- **Configuration Management:** Simple setup wizard for Dream Machine connection, monitoring targets, and automation policies

### Out of Scope for MVP

- Per-tunnel custom configuration profiles (use default settings for all tunnels)
- Multiple Dream Machine management from single interface
- SIEM integration or relay capabilities
- Advanced analytics, reporting, or historical trend analysis
- Configuration templates or bulk operations
- Network topology visualization or discovery
- Integration with external ticketing systems
- Mobile application or remote access capabilities
- Advanced security features (RBAC, audit logging, compliance reporting)

### MVP Success Criteria

The MVP is considered successful when a typical SMB IT administrator can deploy the tool, automatically discover their VPN tunnels, and achieve reliable automated monitoring with business-appropriate remediation policies within a 4-hour setup window. Success includes detection of actual VPN failures within 5 minutes and successful automated restart of failed tunnels with less than 5% false positive rate over a 30-day evaluation period.

## Post-MVP Vision

### Phase 2 Features

**Per-Tunnel Configuration Profiles:**
Individual monitoring and response settings for each VPN tunnel based on criticality, including custom heartbeat targets, failure thresholds, and automation policies. Configuration templates for common tunnel types (production, backup, development) with bulk application capabilities.

### Long-term Vision

**Enterprise SIEM Integration:**
Transform the tool into a network monitoring relay that can forward processed events to existing SIEM platforms (Splunk, QRadar, Sentinel) while maintaining standalone capabilities. Enable bidirectional integration where SIEM systems can trigger remediation actions through the tool's Dream Machine interface.

**Unified Network Operations Platform:**
Expand beyond VPN monitoring to comprehensive Unifi ecosystem management, including wireless access points, switches, and security appliances, creating a complete SMB network automation and monitoring solution.

### Expansion Opportunities

**Managed Service Provider (MSP) Platform:**
Multi-tenant architecture enabling MSPs to monitor and manage Dream Machine deployments across multiple client organizations from centralized NOC interfaces with role-based access controls and billing integration.

## Technical Considerations

### Platform Requirements
- **Target Platforms:** Cross-platform desktop application (Windows, macOS, Linux) with local network deployment
- **Browser/OS Support:** Native application using Wails framework (no browser dependencies for core functionality)
- **Performance Requirements:** Handle continuous syslog ingestion, execute heartbeat checks every 30-60 seconds, maintain sub-5-minute failure detection response time

### Technology Preferences
- **Frontend:** Wails-based UI framework with modern web technologies (HTML/CSS/JavaScript) for cross-platform compatibility
- **Backend:** Go language for monitoring service, SSH client implementation, and syslog processing engine
- **Database:** Lightweight embedded database (SQLite) for configuration storage, monitoring history, and event logging
- **Hosting/Infrastructure:** Local network deployment as standalone application, no cloud dependencies for core operation

### Architecture Considerations
- **Repository Structure:** Monorepo with separate Go backend service and Wails UI frontend, shared configuration schemas
- **Service Architecture:** Single-binary deployment with embedded web UI, background monitoring service, and configuration management
- **Integration Requirements:** SSH client for Dream Machine connections, syslog server for log ingestion, SMTP client for email notifications
- **Security/Compliance:** Secure SSH key management, encrypted credential storage, local-only data processing without external transmission

## Constraints & Assumptions

### Constraints

- **Budget:** Initial development funded as internal project with limited external investment, requiring efficient resource utilization and technology choices that minimize licensing costs
- **Timeline:** MVP delivery target of 3-4 months to establish market validation before considering additional funding or team expansion
- **Resources:** Small development team (1-3 developers) with networking and Go expertise, limited QA resources requiring robust automated testing strategy
- **Technical:** Dream Machine SSH access limitations, syslog format dependencies on Ubiquiti firmware versions, cross-platform deployment complexity with Wails framework

### Key Assumptions

- **Dream Machine SSH access will remain available and stable** across firmware updates without breaking command interfaces
- **Syslog output from Dream Machines contains sufficient detail** to reliably identify VPN tunnel failure events and state changes
- **Target organizations have basic network infrastructure** allowing local deployment of monitoring tools with appropriate network access
- **SMB IT administrators possess sufficient networking knowledge** to configure SSH credentials and understand VPN tunnel concepts
- **Business-hours automation policies provide sufficient value** to justify the complexity over simple always-on automation
- **Go and Wails technology stack will provide adequate performance** for real-time monitoring and cross-platform deployment requirements
- **Organizations will accept local-only deployment model** without requiring cloud-based management or external connectivity
- **SSH-based remediation will resolve majority of VPN tunnel issues** without requiring more complex troubleshooting procedures

## Risks & Open Questions

### Key Risks

- **Dream Machine SSH Command Changes:** Ubiquiti could modify or restrict SSH command interfaces in future firmware updates, breaking automated remediation functionality and requiring rapid adaptation
- **Log Format Instability:** Dream Machine syslog output formats may change across firmware versions, potentially causing monitoring failures until parsing logic is updated
- **SSH Session Concurrency Limits:** Unknown limits on concurrent SSH connections to Dream Machine could interfere with monitoring access during high-activity periods
- **Market Timing Risk:** Ubiquiti might introduce native VPN monitoring features, reducing market demand for third-party solutions
- **Technical Complexity Underestimation:** Go + Wails cross-platform deployment may encounter platform-specific issues that delay MVP delivery or increase support complexity

### Open Questions

- What is the exact SSH command syntax for restarting individual VPN tunnels vs system-wide IPSec service on Dream Machine?
- How do we programmatically discover and enumerate all configured VPN tunnels through SSH interface?
- What specific syslog message patterns indicate VPN tunnel failures vs normal operational events?
- What are the SSH session limits and authentication requirements for automated connections?
- How do we handle Dream Machine firmware updates that might temporarily disrupt monitoring capabilities?
- What is the optimal heartbeat frequency that balances detection speed with network overhead?
- How should the tool behave when both log ingestion and heartbeat validation disagree on tunnel status?

### Areas Needing Further Research

- **Dream Machine SSH API Documentation:** Comprehensive command reference and supported automation interfaces
- **Syslog Event Pattern Analysis:** Real-world testing to identify reliable VPN failure indicators in log streams
- **Network Performance Impact:** Testing heartbeat monitoring frequency effects on network performance and Dream Machine resources
- **Cross-Platform Wails Deployment:** Validation of packaging and distribution approaches for Windows/macOS/Linux targets
- **SSH Security Best Practices:** Secure credential management and key rotation strategies for production deployments
- **Competitive Analysis:** Survey of existing network monitoring solutions to identify differentiation opportunities and pricing benchmarks

## Appendices

### A. Research Summary

**Brainstorming Session Analysis (September 18, 2025):**
Comprehensive ideation session generated 25+ architectural and operational concepts for the monitoring tool. Key findings established hybrid monitoring approach (direct log ingestion + heartbeat validation) as optimal architecture for SMB environments without SIEM infrastructure. Session identified critical requirements including business-hours automation policies, per-tunnel configuration flexibility, and graceful failure handling with smart restart logic.

**Critical Technical Insights:**
- Multi-target heartbeat validation significantly reduces false positives compared to single-target monitoring
- Business-context automation (manual during business hours, automated after hours) addresses operational risk concerns
- Auto-discovery with sensible defaults enables rapid MVP deployment while preserving future customization capabilities
- SSH-based remediation with incremental backoff provides reliable recovery mechanism for most VPN tunnel failures

**Architecture Validation:**
Direct log ingestion approach eliminates SIEM infrastructure dependency while establishing foundation for future enterprise integration. Sequential restart logic (individual tunnels vs system-wide IPSec restart) optimizes recovery efficiency based on failure scope.

### B. Stakeholder Input

**Primary Development Team Consensus:**
- Go + Wails technology stack provides optimal balance of performance, cross-platform compatibility, and development efficiency
- Local deployment model addresses SMB security preferences while minimizing operational complexity
- MVP scope focused on auto-discovery and default configurations accelerates time-to-value over complex customization features

**Target User Validation Requirements:**
- 4-hour setup window represents maximum acceptable deployment complexity for SMB IT administrators
- Business-hours automation policies essential for operational acceptance and risk management
- Sub-5-minute detection time required for meaningful improvement over manual monitoring approaches

### C. References

- **Brainstorming Session Results:** `docs/brainstorming-session-results.md` - Complete ideation output with technical architecture decisions
- **BMAD-METHOD™ Framework:** Structured brainstorming approach used for systematic idea generation and validation
- **Unifi Dream Machine Documentation:** Official Ubiquiti technical specifications and management interfaces
- **Go Programming Language:** Official documentation and best practices for network service development
- **Wails Framework:** Cross-platform application development documentation and deployment guides

## Next Steps

### Immediate Actions

1. **Conduct Dream Machine SSH Command Research** - Document exact syntax for VPN tunnel enumeration, individual restart commands, and system-wide IPSec restart procedures
2. **Validate Syslog Event Patterns** - Set up test environment to capture and analyze Dream Machine log output during VPN failure scenarios
3. **Establish Development Environment** - Configure Go development setup with Wails framework and cross-platform build pipeline
4. **Create Technical Architecture Specification** - Design detailed system architecture based on project brief requirements and research findings
5. **Develop SSH Connection Proof of Concept** - Implement basic SSH client functionality to validate Dream Machine connectivity and command execution

### PM Handoff

This Project Brief provides the full context for **Unifi Dream Machine Monitoring Tool**. Please start in 'PRD Generation Mode', review the brief thoroughly to work with the user to create the PRD section by section as the template indicates, asking for any necessary clarification or suggesting improvements.