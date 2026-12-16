---
title: "IANA Registries for Flags in BGP-LS Segment Routing Policy Extensions"
abbrev: "RFC 9857 Flag Registries"
docname: draft-aravind-idr-rfc9857-iana-flags-latest
date: "2026-12-16"
category: std
ipr: trust200902
submissiontype: IETF
consensus: true
updates: 9857
v: 3
area: "Routing"
workgroup: "Inter-Domain Routing"
keyword:
  - BGP-LS
  - Segment Routing
  - SR Policy
  - IANA
stand_alone: yes
pi:
  toc: "yes"
  sortrefs: "yes"
  symrefs: "yes"
  strict: "yes"
  comments: "yes"
author:
  -
    fullname: "Aravind Babu MahendraBabu"
    organization: "Cisco Systems, Inc."
    country: "India"
    email: "aramahen@cisco.com"
normative:
  I-D.ietf-idr-bgp-ls-sr-policy-admin-flags:
  RFC8126:
  RFC9552:
  RFC9857:
informative:

--- abstract

RFC 9857 defines several flag fields for the advertisement of Segment
Routing Policy information using BGP Link State (BGP-LS), but it does not
create IANA registries for those fields.  This document updates RFC 9857 by
creating the missing registries and populating them with the allocations
defined by RFC 9857.  It also requests BGP-LS TLV code points and assigns
flag bits for SR Policy operational-state extensions under development in
the IDR Working Group.  It makes no change to the protocol encodings or
procedures of RFC 9857.

--- middle

# Introduction {#intro}

{{RFC9857}} defines BGP-LS extensions for advertising Segment Routing (SR)
Policy information.  Several TLVs and sub-TLVs defined by that document
contain flag fields.  Although RFC 9857 specifies the initial flag
assignments and requires unrecognized bits to be ignored, it does not create
IANA registries to manage future assignments.

This document updates RFC 9857 by creating the missing registries and
recording the flag assignments already specified there.  It also requests
BGP-LS TLV code points and assigns code points from two of the new flag
registries for extensions defined by
{{I-D.ietf-idr-bgp-ls-sr-policy-admin-flags}}.  It does not change any
encoding, semantics, or procedure in RFC 9857.

# IANA Considerations {#iana}

IANA is requested to create the registries specified in the following
subsections under the "Border Gateway Protocol - Link State (BGP-LS)
Parameters" registry group
<https://www.iana.org/assignments/bgp-ls-parameters>.

Allocations in each registry are to be made using the Expert Review policy
defined in {{RFC8126}}.  The guidance for designated experts in Section 7.2
of {{RFC9552}} applies to all of these registries.

## SR Policy Candidate Path Descriptor Flags {#cp-descriptor-flags}

IANA is requested to create the "BGP-LS SR Policy Candidate Path Descriptor
Flags" registry for the one-octet Flags field of the SR Policy Candidate Path
Descriptor TLV (554) defined in Section 4 of {{RFC9857}} and to populate it as
follows:

| Bit | Description | Reference |
|---:|---|---|
| 0 | Endpoint is encoded as an IPv6 address (E-Flag) | RFC 9857 |
| 1 | Originator address is encoded as an IPv6 address (O-Flag) | RFC 9857 |
| 2-7 | Unassigned | |
{: #tab-cp-descriptor-flags title="SR Policy Candidate Path Descriptor Flags"}

## SR Binding SID Flags {#binding-sid-flags}

IANA is requested to create the "BGP-LS SR Binding SID Flags" registry for
the two-octet BSID Flags field of the SR Binding SID TLV (1201) defined in
Section 5.1 of {{RFC9857}} and to populate it as follows:

| Bit | Description | Reference |
|---:|---|---|
| 0 | SRv6 data plane (D-Flag) | RFC 9857 |
| 1 | BSID allocated (B-Flag) | RFC 9857 |
| 2 | Specified BSID unavailable (U-Flag) | RFC 9857 |
| 3 | BSID allocated from the SRLB (L-Flag) | RFC 9857 |
| 4 | Fallback BSID allocation (F-Flag) | RFC 9857 |
| 5-15 | Unassigned | |
{: #tab-binding-sid-flags title="SR Binding SID Flags"}

## SRv6 Binding SID Flags {#srv6-binding-sid-flags}

IANA is requested to create the "BGP-LS SRv6 Binding SID Flags" registry for
the two-octet BSID Flags field of the SRv6 Binding SID TLV (1212) defined in
Section 5.2 of {{RFC9857}} and to populate it as follows:

| Bit | Description | Reference |
|---:|---|---|
| 0 | BSID allocated (B-Flag) | RFC 9857 |
| 1 | Specified BSID unavailable (U-Flag) | RFC 9857 |
| 2 | Fallback BSID allocation (F-Flag) | RFC 9857 |
| 3-15 | Unassigned | |
{: #tab-srv6-binding-sid-flags title="SRv6 Binding SID Flags"}

## SR Candidate Path State Flags {#cp-state-flags}

IANA is requested to create the "BGP-LS SR Candidate Path State Flags"
registry for the two-octet Flags field of the SR Candidate Path State TLV
(1202) defined in Section 5.3 of {{RFC9857}} and to populate it as follows:

| Bit | Description | Reference |
|---:|---|---|
| 0 | Administrative shut (S-Flag) | RFC 9857 |
| 1 | Active candidate path (A-Flag) | RFC 9857 |
| 2 | Backup candidate path (B-Flag) | RFC 9857 |
| 3 | Candidate path evaluated (E-Flag) | RFC 9857 |
| 4 | Candidate path has a valid SID list (V-Flag) | RFC 9857 |
| 5 | On-demand next hop instantiated (O-Flag) | RFC 9857 |
| 6 | Delegated to a PCE/controller (D-Flag) | RFC 9857 |
| 7 | Provisioned by a PCE/controller (C-Flag) | RFC 9857 |
| 8 | Drop-Upon-Invalid enabled (I-Flag) | RFC 9857 |
| 9 | Eligible for use as a transit policy (T-Flag) | RFC 9857 |
| 10 | Drop-Upon-Invalid active (U-Flag) | RFC 9857 |
| 11 | Backup ineligible (BI-Flag) | {{I-D.ietf-idr-bgp-ls-sr-policy-admin-flags}} |
| 12 | Ignore service route Prefix SID (IS-Flag) | {{I-D.ietf-idr-bgp-ls-sr-policy-admin-flags}} |
| 13 | Candidate path eligible (PE-Flag) | {{I-D.ietf-idr-bgp-ls-sr-policy-admin-flags}} |
| 14 | Install final node SID (IFN-Flag) | {{I-D.ietf-idr-bgp-ls-sr-policy-admin-flags}} |
| 15 | Unassigned | |
{: #tab-cp-state-flags title="SR Candidate Path State Flags"}

## SR Candidate Path Constraints Flags {#cp-constraints-flags}

IANA is requested to create the "BGP-LS SR Candidate Path Constraints Flags"
registry for the two-octet Flags field of the SR Candidate Path Constraints
TLV (1204) defined in Section 5.6 of {{RFC9857}} and to populate it as
follows:

| Bit | Description | Reference |
|---:|---|---|
| 0 | SRv6 data plane (D-Flag) | RFC 9857 |
| 1 | Protected SID preference (P-Flag) | RFC 9857 |
| 2 | Unprotected SID preference (U-Flag) | RFC 9857 |
| 3 | Use only SIDs of the specified algorithm (A-Flag) | RFC 9857 |
| 4 | Use only SIDs of the specified topology (T-Flag) | RFC 9857 |
| 5 | Strict protected or unprotected SID constraint (S-Flag) | RFC 9857 |
| 6 | Fixed path (F-Flag) | RFC 9857 |
| 7 | Hop-by-hop path (H-Flag) | RFC 9857 |
| 8-15 | Unassigned | |
{: #tab-cp-constraints-flags title="SR Candidate Path Constraints Flags"}

## SR Disjoint Group Constraint Request Flags {#disjoint-request-flags}

IANA is requested to create the "BGP-LS SR Disjoint Group Constraint Request
Flags" registry for the one-octet Request Flags field of the SR Disjoint Group
Constraint sub-TLV (1211) defined in Section 5.6.4 of {{RFC9857}} and to
populate it as follows:

| Bit | Description | Reference |
|---:|---|---|
| 0 | SRLG disjointness requested (S-Flag) | RFC 9857 |
| 1 | Node disjointness requested (N-Flag) | RFC 9857 |
| 2 | Link disjointness requested (L-Flag) | RFC 9857 |
| 3 | Lower-level disjointness fallback allowed (F-Flag) | RFC 9857 |
| 4 | Default best-path fallback allowed (I-Flag) | RFC 9857 |
| 5-7 | Unassigned | |
{: #tab-disjoint-request-flags title="SR Disjoint Group Constraint Request Flags"}

## SR Disjoint Group Constraint Status Flags {#disjoint-status-flags}

IANA is requested to create the "BGP-LS SR Disjoint Group Constraint Status
Flags" registry for the one-octet Status Flags field of the SR Disjoint Group
Constraint sub-TLV (1211) defined in Section 5.6.4 of {{RFC9857}} and to
populate it as follows:

| Bit | Description | Reference |
|---:|---|---|
| 0 | SRLG disjointness achieved (S-Flag) | RFC 9857 |
| 1 | Node disjointness achieved (N-Flag) | RFC 9857 |
| 2 | Link disjointness achieved (L-Flag) | RFC 9857 |
| 3 | Lower-level disjointness fallback used (F-Flag) | RFC 9857 |
| 4 | Best-path fallback used (I-Flag) | RFC 9857 |
| 5 | Constraint not achieved; path invalidated (X-Flag) | RFC 9857 |
| 6-7 | Unassigned | |
{: #tab-disjoint-status-flags title="SR Disjoint Group Constraint Status Flags"}

## SR Bidirectional Group Constraint Flags {#bidirectional-flags}

IANA is requested to create the "BGP-LS SR Bidirectional Group Constraint
Flags" registry for the two-octet Flags field of the SR Bidirectional Group
Constraint sub-TLV (1214) defined in Section 5.6.5 of {{RFC9857}} and to
populate it as follows:

| Bit | Description | Reference |
|---:|---|---|
| 0 | Reverse path (R-Flag) | RFC 9857 |
| 1 | Co-routed bidirectional path (C-Flag) | RFC 9857 |
| 2-15 | Unassigned | |
{: #tab-bidirectional-flags title="SR Bidirectional Group Constraint Flags"}

## SR Metric Constraint Flags {#metric-constraint-flags}

IANA is requested to create the "BGP-LS SR Metric Constraint Flags" registry
for the one-octet Flags field of the SR Metric Constraint sub-TLV (1215)
defined in Section 5.6.6 of {{RFC9857}} and to populate it as follows:

| Bit | Description | Reference |
|---:|---|---|
| 0 | Optimization metric (O-Flag) | RFC 9857 |
| 1 | Metric margin present (M-Flag) | RFC 9857 |
| 2 | Absolute metric margin (A-Flag) | RFC 9857 |
| 3 | Metric bound present (B-Flag) | RFC 9857 |
| 4-7 | Unassigned | |
{: #tab-metric-constraint-flags title="SR Metric Constraint Flags"}

## SR Segment List Flags {#segment-list-flags}

IANA is requested to create the "BGP-LS SR Segment List Flags" registry for
the two-octet Flags field of the SR Segment List TLV (1205) defined in
Section 5.7 of {{RFC9857}} and to populate it as follows:

| Bit | Description | Reference |
|---:|---|---|
| 0 | SRv6 SID list (D-Flag) | RFC 9857 |
| 1 | Explicit candidate path (E-Flag) | RFC 9857 |
| 2 | SID list computed (C-Flag) | RFC 9857 |
| 3 | SID list verification passed or not required (V-Flag) | RFC 9857 |
| 4 | First segment resolved (R-Flag) | RFC 9857 |
| 5 | Dynamic-path computation failed (F-Flag) | RFC 9857 |
| 6 | All SIDs belong to the specified algorithm (A-Flag) | RFC 9857 |
| 7 | All SIDs belong to the specified topology (T-Flag) | RFC 9857 |
| 8 | SID list removed due to a monitoring fault (M-Flag) | RFC 9857 |
| 9 | Administrative shut (S-Flag) | {{I-D.ietf-idr-bgp-ls-sr-policy-admin-flags}} |
| 10 | Segment list eligible (PE-Flag) | {{I-D.ietf-idr-bgp-ls-sr-policy-admin-flags}} |
| 11-15 | Unassigned | |
{: #tab-segment-list-flags title="SR Segment List Flags"}

## SR Segment Flags {#segment-flags}

IANA is requested to create the "BGP-LS SR Segment Flags" registry for the
two-octet Flags field of the SR Segment sub-TLV (1206) defined in Section
5.7.1 of {{RFC9857}} and to populate it as follows:

| Bit | Description | Reference |
|---:|---|---|
| 0 | SID present (S-Flag) | RFC 9857 |
| 1 | Explicitly provisioned SID (E-Flag) | RFC 9857 |
| 2 | SID verification passed or not required (V-Flag) | RFC 9857 |
| 3 | SID resolution passed or not required (R-Flag) | RFC 9857 |
| 4 | Algorithm in the segment descriptor is valid (A-Flag) | RFC 9857 |
| 5-15 | Unassigned | |
{: #tab-segment-flags title="SR Segment Flags"}

## SR Segment List Metric Flags {#segment-list-metric-flags}

IANA is requested to create the "BGP-LS SR Segment List Metric Flags"
registry for the one-octet Flags field of the SR Segment List Metric sub-TLV
(1207) defined in Section 5.7.2 of {{RFC9857}} and to populate it as follows:

| Bit | Description | Reference |
|---:|---|---|
| 0 | Metric margin present (M-Flag) | RFC 9857 |
| 1 | Absolute metric margin (A-Flag) | RFC 9857 |
| 2 | Metric bound present (B-Flag) | RFC 9857 |
| 3 | Computed metric value present (V-Flag) | RFC 9857 |
| 4-7 | Unassigned | |
{: #tab-segment-list-metric-flags title="SR Segment List Metric Flags"}

## Additional BGP-LS TLV Code Point Allocations {#admin-flags-tlvs}

IANA maintains the "BGP-LS NLRI and Attribute TLVs" registry under the
"Border Gateway Protocol - Link State (BGP-LS) Parameters" registry group.
IANA is requested to allocate two distinct code points from this registry for
the extensions defined by
{{I-D.ietf-idr-bgp-ls-sr-policy-admin-flags}}, as follows:

| Value | Description | Reference |
|---:|---|---|
| TBD1 | SR Maximum Segment Lists Constraint | {{I-D.ietf-idr-bgp-ls-sr-policy-admin-flags}}, Section 5.1 |
| TBD2 | SR Policy Pre-emption Priority | {{I-D.ietf-idr-bgp-ls-sr-policy-admin-flags}}, Section 6 |
{: #tab-admin-flags-tlvs title="Additional BGP-LS TLV Code Point Allocations"}

The registration policy for this registry is Expert Review as specified in
{{RFC9552}}.  The values TBD1 and TBD2 are to be replaced by the values
assigned by IANA.

# Manageability Considerations {#manageability}

This document creates IANA registries and makes no change to the manageability
considerations of {{RFC9857}}.

# Security Considerations {#security}

This document creates IANA registries and makes no change to the security
considerations of {{RFC9857}}.  The Expert Review process is intended to
prevent conflicting flag assignments and to ensure that the semantics and
operational consequences of new flags are adequately documented.

--- back
