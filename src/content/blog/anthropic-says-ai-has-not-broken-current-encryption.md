---
title: "Anthropic says its AI hasn't broken current encryption standards"
description: "Rumors said an Anthropic model had cracked RSA-2048. A review group's statement and Anthropic's papers say the results fall far short of breaking today's standards. What is established so far, and what isn't."
pubDate: 'Dec 01 2026 09:00'
imageHeadline: 'RSA-2048 rumor vs. what Anthropic published'
imageTag: 'Cryptography'
imageExpression: 'squint'
heroImage: '../../assets/post-images/anthropic-says-ai-has-not-broken-current-encryption.png'
imageTheme: 'green'
---

As of Dec 1, 2026, the rumor that an Anthropic model had cracked RSA-2048 is not supported by what has been published. [The Verge's report](https://www.theverge.com/ai-artificial-intelligence/1047388/a-mystery-cybersecurity-paper-is-sowing-panic-in-the-ai-world) walks through how a weekend of speculation ended, and what the published material actually says.

## How the rumor started

Early Sunday, Anthropic software engineer Steve Weis posted "Cryptography Incident Review Group" on X, with a link to a bare-bones website. The site listed "a group of cryptographers" from institutions such as Stanford, MIT and IBM Research, whose goal was dealing with advances in the field, including how to disclose a high-profile "break" in today's encryption. It had little else, only a placeholder link to a statement that had not been published yet.

That was enough. All weekend, AI commentators had speculated that Anthropic had found a vulnerability in RSA-2048, a core algorithm in modern security. On Friday evening an app developer posted a rumor that an Anthropic model had cracked 2048-bit RSA, and Elon Musk replied that he had "heard this from a few people."

## What was published

On Monday the review group (CIRG) published its statement, and Anthropic published a set of four theoretical papers. According to the report:

- CIRG says that on November 16th Anthropic showed some members mathematical results related to "post-quantum" cryptography, meaning systems meant to withstand attacks by future quantum computers.
- CIRG says the results currently fell "far short of compromising the current NIST" standards, and that the industry should keep moving toward post-quantum cryptography.
- Anthropic wrote: "The results do not have practical, real-world consequences for today's security systems."
- CIRG also urged AI labs to work with the cryptographic community to stress-test current and future systems and to be transparent about "what they tried, which systems resisted attack, and how much effort they devoted to each."

Before the papers appeared, cryptographer Nadim Kobeissi said he had a copy of the paper Anthropic planned to publish and that it was not about 2048-bit RSA. Coinbase's CSO Jeff Lunglhofer wrote on X that what was reportedly coming was a quantum algorithm on module lattices with no practical application, and that if it holds up, the quantum security of module lattices is "not as strong as we expected it to be." He added that "even that isn't certain."

## The bigger point in the coverage

MIT professor Vinod Vaikuntanathan argued that cryptography has long relied on the failure of human attempts to break cryptosystems as evidence of their security, and that frontier AI models should now be tasked with trying to break them. In his words, "the future of cryptography cannot depend solely on the hope that our existing assumptions survive AI."

## What this doesn't say

- I have not read the four papers. The details above come from a news report of the statement and the papers, not from the papers themselves.
- The report says the results are theoretical and not a practical attack today. It also says there is work to do on post-quantum security. Both are true at once.
- A separate post by Bruce Schneier relays a Guardian report that the result targets ML-KEM, a NIST post-quantum standard, and that the attack requires a quantum computer. I have not verified that report, and it is not part of The Verge's account.
- The story was still moving as of this writing, and the report was updated after the papers were published.

## What I'd take from it

For anyone running systems, the reported consequence is narrow: nothing about today's RSA deployments changed, and the review group's advice is to continue the move to post-quantum cryptography. Schneier's own takeaway in the same post is crypto agility, meaning systems that can swap in new algorithms easily. That is a design property you can check in your own stack now, without waiting for the papers to be dissected.

*This post summarizes The Verge's reporting and adds my own reading. I have not reviewed the underlying papers.*
