<p align="center">
  <img src="assets/ragtrap-icon.png" alt="RAGtrap" width="150">
</p>

<h1 align="center">RAGtrap</h1>

<p align="center">
  <b>Source revocation and indexed provenance lookup for poisoned RAG corpora.</b><br>
  Built at <a href="https://ai-horizon-labs.github.io/">AI Horizon Labs</a>.
</p>

Retrieval-augmented generation answers questions from passages retrieved out of a corpus, and a
few poisoned passages are enough to steer those answers. In PoisonedRAG, five malicious passages
per target question made the model return the attacker's answer for about 90% of the tested
questions, in a knowledge base of millions of texts. Once a source is known to be compromised,
recovery means finding every passage it supplied and removing those, without discarding the
unrelated content around them.

RAGtrap records a signed provenance entry for every passage at ingestion, indexed by source and
by content hash. Tracing a suspect passage is then one hash lookup and no language-model request.
Revoking a source removes only its passages. Exact hashing cannot attribute content changed after
ingestion, nor content supplied by more than one source, so RAGtrap is a recovery layer for a
source already known to be compromised. It does not detect or prevent poisoning.

## What the evaluation measured

| | |
|---|---|
| Tracing one suspect passage | 78.7 µs and no model request, against 64.5 ms for RAGOrigin and 1.7 s for RAGForensics on the same 1,000 suspects |
| Benign chunks removed when a source is revoked | none, while deleting every document that holds a poisoned passage removes 672 benign chunks among the 1,290 it deletes |
| Locating and deleting 100 chunks in a corpus of 4,364,162 | 42.8 µs through the source index, 208 ms scanning the corpus |
| Recall when suspects are rewritten after ingestion | 0.99, 0.69 and 0.50 when each one is rewritten with probability 0, 0.3 and 0.5, always at precision 1.00 |
| Cost of signing at ingestion | 55.7 µs per chunk with Ed25519, a 64-byte signature in a 575-byte record |

The paper appeared at SBSeg 2026, in the undergraduate and early-research workshop (WTICG), and
its artifact received the four seals of the SBSeg 2026 artifact evaluation: Available, Functional,
Sustainable and Reproducible ([official results](https://doc-artefatos.github.io/sbseg2026/results.html)).

## The paper page

The project page has the mechanism, the three results as animated figures, a short video and the PDF.

<p align="center">
  <a href="https://ragtrap.github.io/">
    <img src="assets/ragtrap-page.png" alt="Project page of RAGtrap" width="720">
  </a>
</p>

## Repositories

<table>
<tr>
<td width="300" valign="middle">
<a href="https://github.com/CristhianKapelinski/sbseg2026-ragtrap"><img src="assets/ragtrap-icon.png" alt="sbseg2026-ragtrap" width="120"></a>
</td>
<td valign="middle">
<a href="https://github.com/CristhianKapelinski/sbseg2026-ragtrap"><b>sbseg2026-ragtrap</b></a><br>
The artifact of the paper. The ingestion gate, the source and content-hash indices, revocation and traceback, the two baselines run on the same suspects, and the scripts that rerun every experiment. It stays at its original address because the published paper cites it.
</td>
</tr>
<tr>
<td width="300" valign="middle">
<a href="https://github.com/RAGtrap/ragtrap.github.io"><img src="assets/ragtrap-page.png" alt="ragtrap.github.io" width="280"></a>
</td>
<td valign="middle">
<a href="https://github.com/RAGtrap/ragtrap.github.io"><b>ragtrap.github.io</b></a><br>
The source of the project page, in English, Portuguese and Spanish.
</td>
</tr>
</table>

## People

We work at [AI Horizon Labs](https://ai-horizon-labs.github.io/), a research group on
artificial intelligence and software engineering at the Universidade Federal do Pampa
(UNIPAMPA), on the Alegrete campus in Rio Grande do Sul, Brazil.

<table>
<tr>
<td width="140" valign="top" align="center">
<a href="https://github.com/CristhianKapelinski"><img src="https://github.com/CristhianKapelinski.png?size=200" width="120" alt="Cristhian Kapelinski"></a>
</td>
<td valign="top">
<b>CRISTHIAN KAPELINSKI</b> works on security, privacy, and machine learning at AI Horizon Labs, Universidade Federal do Pampa (UNIPAMPA). He has held research fellowships with the Brazilian National Research and Education Network (RNP), where he led the AnonShield and AnonLFI pseudonymization frameworks, with the Instituto Tecnológico de Aeronáutica (ITA), and with the LARC laboratory of the University of São Paulo (USP). His interests include privacy and memorization in language models, their use in security operations and the attacks against them, and large-scale measurement of software ecosystems.
<br><br>
<a href="https://orcid.org/0009-0005-5750-022X">ORCID</a> ·
<a href="http://lattes.cnpq.br/0100277568164430">Lattes</a> ·
<a href="https://scholar.google.com/citations?user=lV1lq-0AAAAJ">Scholar</a> ·
<a href="https://github.com/CristhianKapelinski">GitHub</a> ·
<a href="https://www.linkedin.com/in/cristhiankapelinski">LinkedIn</a>
</td>
</tr>
<tr>
<td width="140" valign="top" align="center">
<a href="https://github.com/diegokreutz"><img src="https://github.com/diegokreutz.png?size=200" width="120" alt="Diego Kreutz"></a>
</td>
<td valign="top">
<b>DIEGO KREUTZ</b> is a professor and researcher at AI Horizon Labs, Universidade Federal do Pampa (UNIPAMPA), where he has taught since 2008 and coordinates the group. He received the B.S. degree in computer science and the M.Sc. degrees in production engineering and in informatics from the Universidade Federal de Santa Maria (UFSM), and the Ph.D. degree in computing, and has carried out research at the University of Lisbon, the University of Luxembourg and Monash University. His interests include cybersecurity and adversarial AI, language models, AutoML, distributed systems and networks, and software artifact engineering.
<br><br>
<a href="https://orcid.org/0000-0003-0830-0238">ORCID</a> ·
<a href="http://lattes.cnpq.br/2781747995973774">Lattes</a> ·
<a href="https://scholar.google.com/citations?user=JcL8biEAAAAJ">Scholar</a> ·
<a href="https://github.com/diegokreutz">GitHub</a> ·
<a href="https://www.linkedin.com/in/diegokreutz/">LinkedIn</a>
</td>
</tr>
</table>

Lattes is the Brazilian national registry of researcher CVs, maintained by CNPq, the federal
research council.

## Citing

```bibtex
@inproceedings{kapelinski2026ragtrap,
  author    = {Cristhian Kapelinski and Diego Kreutz},
  title     = {RAGtrap: Source Revocation and Indexed Provenance Lookup for Poisoned RAG Corpora},
  booktitle = {Anais Estendidos do XXVI Simp{\'o}sio Brasileiro de Ciberseguran{\c{c}}a},
  location  = {Arma{\c{c}}{\~a}o dos B{\'u}zios/RJ},
  year      = {2026},
  pages     = {687--700},
  publisher = {SBC},
  address   = {Porto Alegre, RS, Brasil},
  doi       = {10.5753/sbseg_estendido.2026.29850},
  url       = {https://sol.sbc.org.br/index.php/sbseg_estendido/article/view/44517}
}
```
