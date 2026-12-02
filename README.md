# AutistAudit

Zero-trust hardware and firmware verification.

AutistAudit checks what is actually in firmware — independently, from the shipped binary, not from a vendor's word for it. Vendor SBOMs diverge from the shipped binary; we measure the divergence and report it.

## Services

All services are fixed-scope engagements. Contact us for a start date and a written scope before any work begins.

### 1. Verified SBOM + Divergence Report

Independent binary-derived SBOM verification. We build the SBOM from the firmware binary itself, compare it against the vendor-supplied SBOM, and report every divergence — components present in the binary but missing from the vendor SBOM, versions that do not match, and components in the vendor SBOM that are not in the binary.

- Price: $3,000–$8,000, fixed
- Time: 1–2 weeks
- Retest included

### 2. Legacy Firmware Assurance

Firmware assurance for abandoned and legacy devices — devices whose vendor no longer ships updates, but which are still in service. Scope and findings are agreed in writing before work starts.

- Time: 2–3 weeks
- Price: on application

### 3. Power Mobility Device / Mobility Firmware Verification

Firmware verification for power mobility devices. The device owner keeps control of their own equipment; verification reports what the firmware actually contains and does.

- Price: on application

### 4. W³ Verified Provenance Audit

"W³ — Who Watches the Watchmen?" An audit of the bench instruments themselves: the tools, calibration, and provenance behind a verification claim, so a claim can be checked instead of taken on trust.

- Price: on application

## Proof: the Sample Kill

Public proof, not a promise. The OpenWrt 23.05.5 audit (the Sample Kill) found **23 CVEs — 3 critical, 6 high, 13 medium, 1 low** — with 2 components fingerprinted. Scan time: **8.44 s core**.

The full Sample Kill write-up is being published on autistaudit.com. The numbers above are from that audit.

## How it works

1. You send the firmware binary and the vendor SBOM (where one exists).
2. We verify from the binary and write the divergence report.
3. You get the report, the binary-derived SBOM, and a retest after fixes.

## Contact

Email: jamesmarcusanderson@protonmail.com

Website: https://autistaudit.com

## Free forever

The code and documentation in this repository are free and open. The verification services above are the paid part, and they live on autistaudit.com — not as a paywall on this repository.
