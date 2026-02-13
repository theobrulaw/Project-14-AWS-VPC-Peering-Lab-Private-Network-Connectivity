# Project-14-AWS-VPC-Peering-Lab-Private-Network-Connectivity

## Overview
This project demonstrates secure private communication between two Amazon Virtual Private Clouds (VPCs) using AWS VPC Peering.

The lab was completed as part of hands-on cloud infrastructure training with Dr. Damian Igbe and Cloud Technology Experts.

## Architecture
- Two isolated VPCs with non-overlapping CIDR blocks
- VPC Peering Connection enabling private network traffic
- Route tables configured for inter-VPC routing
- EC2 instances deployed in each VPC for connectivity testing
- Security Groups controlling permitted traffic

## Key Learnings
- CIDR blocks must not overlap for VPC peering to function
- Peering requires explicit route table updates in each VPC
- Traffic flows privately across AWS’s backbone network
- Security Groups enforce instance-level access control
- VPC Peering does not support transitive routing

## Outcome
- Successfully established private connectivity between two VPCs
- Verified traffic flow using EC2 private IP communication
- Implemented secure routing without internet exposure
- Gained hands-on experience with AWS network architecture
