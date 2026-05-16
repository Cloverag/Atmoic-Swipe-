
Ticket Contents
Description
This project proposes the development and standardization of Gossipsub 1.4, an extension to the libp2p pubsub protocol designed to support efficient large message propagation.

Current Gossipsub implementations are optimized for relatively small messages. However, emerging decentralized systems increasingly require reliable dissemination of large payloads, including:

distributed AI model updates
large event logs and telemetry streams
decentralized coordination data
state snapshots
agent communication payloads

Handling large messages efficiently requires improvements in segmentation, propagation strategies, and reconstruction mechanisms while preserving the robustness and scalability of Gossipsub.

This work follows the libp2p Specification Roadmap Framework, where specifications evolve through implementation, interoperability testing, and iterative RFC discussions.

The large-message propagation approach has already been prototyped in two independent implementations:

py-libp2p
nim-libp2p

The goal of this project is to formalize the design and move the protocol through the specification lifecycle, including:

creating a specification PR in the libp2p/specs repository
documenting the protocol design and wire formats
validating interoperability across implementations
progressing the protocol toward Candidate Recommendation status

The project will be conducted under C4GT 2026.

Goals & Mid-Point Milestone
Goals

[Document the Gossipsub 1.4 large-message handling design based on existing py-libp2p and nim-libp2p prototypes]


[Define wire formats and message segmentation mechanisms for efficient large payload propagation]


[Create and submit a specification PR to the libp2p/specs repository following the RFC process]


[Develop interoperability tests validating large message propagation between py-libp2p and nim-libp2p implementations]


[Document protocol flows, security considerations, and upgrade/compatibility strategy for ecosystem adoption]


[Prepare the specification and documentation required for progression toward Working Draft and Candidate Recommendation status]


[Goals Achieved By Mid-point Milestone: initial spec draft completed, wire format and segmentation model defined, interoperability validation between py-libp2p and nim-libp2p prototypes, and RFC PR opened in the libp2p specs repository]

Setup/Installation
Development and testing will rely on existing implementations:

py-libp2p
nim-libp2p

Development environment requirements include:

Python development environment (for py-libp2p)
Nim toolchain (for nim-libp2p)
Access to libp2p test networks
libp2p specs repository for drafting the specification

Reference repositories:

libp2p/specs
py-libp2p
nim-libp2p

Expected Outcome
By the end of the project, the following outputs should be produced:

A complete Gossipsub 1.4 specification proposal supporting large message handling.

A spec PR submitted to the libp2p/specs repository following the RFC process.

Detailed documentation including:
protocol overview
wire format definitions
message propagation flow
segmentation and reconstruction mechanisms
upgrade and compatibility strategy

Interoperability validation between py-libp2p and nim-libp2p implementations.

Interoperability test reports demonstrating reliable large-message propagation.

Documentation supporting progression of the protocol toward Working Draft and Candidate Recommendation status.

The final output should position Gossipsub 1.4 as a formal candidate extension to the libp2p pubsub specification.

Acceptance Criteria
A specification PR is submitted to the libp2p/specs repository

The specification includes:

protocol overview
wire format definitions
message propagation flow diagrams
segmentation and reassembly model
security considerations
upgrade path

Interoperability is demonstrated between py-libp2p and nim-libp2p prototypes

Interoperability tests are documented and reproducible

The specification meets requirements for Working Draft status within the libp2p spec lifecycle

Implementation Details
The project will follow the libp2p specification lifecycle roadmap.

Existing Implementations

Prototype implementations already exist in:

py-libp2p
nim-libp2p

These implementations will be used to validate and refine the specification.

Large Message Handling Approach

The protocol introduces mechanisms for:

Message Segmentation
Large payloads are split into multiple segments prior to propagation.

Each segment includes:

message identifier
segment index
total segment count
integrity verification metadata

Message Reconstruction

Receiving peers reconstruct the full message after collecting all segments.

Mechanisms include:

ordered reassembly
integrity verification
missing segment recovery strategies

Propagation Strategy

Segments propagate through the existing Gossipsub gossip mesh, while minimizing redundant traffic.

Potential techniques include:

adaptive gossip propagation
prioritized segment forwarding
efficient retransmission strategies
Interoperability Testing

Interoperability validation will include:

cross-language message propagation
large message transmission under network churn
testing under high-latency and packet-loss conditions

Specification Work

The spec PR will include:

protocol overview
wire formats
flow diagrams
security considerations
compatibility and upgrade strategy

Mockups/Wireframes
Publisher
│
│
Large Message
│
Segmentation Layer
│
| Segment 1 | Segment 2 | Segment 3 |
│
Gossipsub Gossip Mesh
│
Peers Receive Segments
│
Reassembly Layer
│
Reconstructed Message

Product Name
libp2p specs

Organisation Name
NSUT x SEETA x AIC

Domain
Open Source Library

Tech Skills Needed
Python, Selenium, Database, TypeScript

Mentor(s)
@seetadev, @johannamoran

Academic adviser: Dr. MPS Bhatia

Category
Research