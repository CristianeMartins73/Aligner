# RC360° Aligner Studio

**Sistema clínico de alinhadores da Dra. Cristiane Martins.**
Linha independente — base portada do Ecossistema de Protocolos antigo (que continua intacto na pasta original).

> *"Eu não olho só para dentes. Eu observo desenvolvimento."*

---

## Estrutura da pasta

```
RC360-Aligner-Studio/
├── RC360-Aligner-Studio.html                    ← Aplicação principal (abra no browser)
├── RC360-Aligner-Studio.v0.1-biblioteca-limpa.html ← Backup do primeiro MVP (Biblioteca limpa, 26-Mai-2026)
├── protocols.json                                ← 80 protocolos exportados (referência)
├── authors.json                                  ← 12 autores
├── references.json                               ← 11 referências
└── README.md                                     ← este ficheiro
```

## Como usar

1. Abra `RC360-Aligner-Studio.html` no Chrome, Safari ou Firefox.
2. Funciona 100% offline. Os dados locais ficam no browser via localStorage com chave **`rc360_aligner_studio_v1`** — isolada do Ecossistema antigo. Pode usar os dois ao mesmo tempo sem colisão.

## Estado atual (26-Mai-2026)

**O que está aqui:**
- Cópia integral do Ecossistema antigo, com identidade adaptada à marca RC360°.
- **Toda a funcionalidade do antigo está preservada**: 7 tabs (Início · Protocolos · Angel · Autores · Biblioteca · Planeamento · Guia), ficha de caso clínico em 9 secções, motor de diagnóstico, gerador iOrtho, catálogo visual Angel com 31 cartões.
- 80 protocolos · 12 autores · 11 referências carregados.

**O que muda em relação ao antigo:**
- Título e header: `RC360° Aligner Studio` + tagline + Dra. Cristiane Martins.
- localStorage isolado (`rc360_aligner_studio_v1`) — os dados do antigo não interferem com este nem vice-versa.

**Promessa explícita:** os ficheiros originais em `/Curso Susana Palma/` não foram alterados em momento algum.

## Próximas iterações

A trabalhar a partir daqui:
- Tornar a estrutura **mais lógica e objetiva** (a Cristiane disse: "tem que deixar ele mais lógico, mais objetivo").
- Reorganizar protocolos pela classificação de Angle (em vez de só RNO/MARPE/Postural/etc).
- Integrar voz da Dra. Cristiane como notas dela em cada protocolo, sem apagar a voz dos autores originais.
- Pequenas afinações de fluxo conforme a Cristiane for navegando.

## Backup

Cada alteração estrutural cria backup com data:
```
RC360-Aligner-Studio.YYYY-MM-DD.html
```
