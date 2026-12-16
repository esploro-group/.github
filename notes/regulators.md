← [Esploro Group on GitHub](https://github.com/esploro-group)

# Where the standards are set

A few regulators decide what "good" looks like for AI in finance, and the rest of the world tends to follow them. We build to their expectations first:

- **United Kingdom.** The FCA pioneered the regulatory sandbox, and it now runs live testing for AI in financial services. Its Consumer Duty judges firms by the outcomes customers actually get, whether a person or a model served them. The PRA's model risk principles set the bar for banks' models, AI included. [regulus](https://github.com/esploro-group/regulus) maps its controls to FCA and PRA expectations.
- **Singapore.** MAS set out the FEAT principles (fairness, ethics, accountability and transparency) for AI in finance. Through Veritas and Project MindForge it worked with the industry on tooling to assess AI and on a risk framework for generative AI, and it has since proposed supervisory guidelines on AI risk management. It is one of the clearest examples of a regulator and an industry building the tooling together. We don't encode MAS rules yet. If you know them, [mapping our controls to MAS expectations](https://github.com/esploro-group/regulus/issues/84) is one of the most useful things you could bring here.
- **India.** In December 2026 the Reserve Bank of India set out its expectations for AI in two documents. The first is its Model Risk Management Guidance, which takes effect in April 2027 and treats AI models and chatbots as models to validate. It sets specific safeguards for agentic AI: limits on permitted actions, prior authorisation, least privilege, end-to-end traceability and kill switches. The second is its guidance on responsible adoption of AI, which covers telling customers when AI is used and giving them access to a human. India is one of the two markets our research covers, and we're mapping our controls to both documents. Contributions are welcome for [regulus](https://github.com/esploro-group/regulus/issues/85), [closegate](https://github.com/esploro-group/closegate/issues/79) and [autoxgb](https://github.com/esploro-group/autoxgb/issues/121).
- **European Union.** The AI Act and DORA turn AI and operational resilience into enforceable obligations, with credit scoring treated as a high-risk use.
- **United States.** SEC and FINRA rules on communications, best interest and market access apply to automated systems as they do to people.

Our controls are written so that the evidence one regulator asks for can be produced for another. One audit trail, mapped to several frameworks, beats a separate project per jurisdiction.

If you work on these problems, as a quant, an ML engineer, a compliance or risk practitioner, or a researcher, we'd like to hear from you in [Discussions](https://github.com/orgs/esploro-group/discussions).
