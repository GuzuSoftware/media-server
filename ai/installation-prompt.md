# Start an AI-assisted installation

Copy the following prompt into your preferred AI assistant. Provide the repository link or the relevant documents as readable input.

> I want to build or restore my own personal media server using this repository as a technical reference. Read README.md, AGENTS.md and the relevant guides. Communicate in my preferred language. First discover my requirements, hardware, operating system, storage, existing data, network, desired media libraries and security preferences. Ask for a domain and DNS provider only if external access is needed. Inspect existing settings before proposing changes. Do not ask me to paste passwords, private keys or tokens; I will enter them locally. Present a tailored installation plan and wait for approval before modifying anything. Guide me one step at a time, verify actual results, and stop if a change risks data loss or unexpected exposure. After setup, verify the installed services and prepare a private recovery record in my language. Do not write my data or installation progress to the repository.

If your assistant cannot read the repository, provide the Markdown documents directly. Do not grant access to unrelated accounts or production secrets merely to read the instructions.

## Optional follow-up for an existing local server

Use this prompt with the [hybrid guide](../docs/hybrid-access.md) when you want to add remote access.

> Preserve my existing local services. Ask which devices need shell access, Web UI administration or playback. Start with one read-only check at a time. Keep real addresses, identifiers and secrets local. Confirm a recovery path before any network or firewall change and wait for my approval. Verify OpenSSH keys over LAN and Tailscale separately. Add only the requested web routes. Test from an external network, such as a mobile hotspot. Verify that authorized users can connect and unauthorized users are denied. Check playback and the torrent list where applicable. Review DHCP, DNS and firewall scope after a subnet change. Record untested steps honestly and give me a private recovery checklist in my language. Do not write to GitHub.
