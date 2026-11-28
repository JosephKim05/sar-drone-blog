# SAR Drone Build Log

I'm Joseph Kim, a UIUC engineering student and ROK Marine Corps veteran. This site documents an **aerial casualty-location proof of concept** I built for the Cozad New Venture Competition (Oct–Nov 2026).

The project has two chapters:

- **[Chapter 1: Search Path](chapter-1-search-path/index.md)** plans a "lawnmower" flight path so the drone photographs the whole search area with no gaps.
- **[Chapter 2: Person Detection](chapter-2-person-detection/index.md)** scans those photos and flags likely people **for a human to review**.

!!! success "Best result so far"
    A YOLOv8s detector fine-tuned on HERIDAL (top-down drone photos of wilderness) scored **0.92 precision, 0.86 recall and 0.93 mAP50** on HERIDAL's held-out test set. Scores are per 640 px tile. Code and details: [aerial-person-detection](https://github.com/JosephKim05/aerial-person-detection).

!!! warning "Prototype, not a product"
    These tools are early experiments. Read the [Limits](limits.md) page before drawing conclusions.

!!! info "What's next"
    In Nov 2026 this work grew into **ProofFlight**: software that stress-tests drone vision AI under blur, low light, fog and altitude changes to find where it fails before flight.

Updates and lessons learned go in the [Blog](blog/index.md). New terms are defined in the [Glossary](glossary.md).
