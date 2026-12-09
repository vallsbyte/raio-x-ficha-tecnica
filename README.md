<div align="center">

# 🩻 raio-x-ficha-tecnica

```
$ raio-x scan --categoria baterias
[api]  1.3k anúncios lidos
[gap]  412 com atributos faltando (voltagem, capacidade, compatibilidade…)
[ai]   sugestões geradas a partir de título + descrição
[xlsx] correcoes.xlsx exportado ✔
```

**Auditor de ficha técnica de anúncios do Mercado Livre com sugestões por IA.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white&labelColor=0d1117)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white&labelColor=0d1117)
![Claude](https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white&labelColor=0d1117)
![ML API](https://img.shields.io/badge/Mercado_Livre_API-OAuth2-FFE600?style=flat-square&labelColor=0d1117)

</div>

---

## `> problema`

Anúncio com ficha técnica incompleta perde exposição e cai em revisão. Achar o que falta em centenas de anúncios, campo por campo, é trabalho de dias.

## `> solução`

App local (FastAPI + UI web) que:

1. Autentica na **API oficial do Mercado Livre** via OAuth2 com `refresh_token` (`offline_access`).
2. Puxa os anúncios e os atributos exigidos pela categoria.
3. Mostra **o que falta** em cada anúncio.
4. Sugere valores extraídos do título e da descrição, com **IA (Claude API) opcional** para os casos difíceis.
5. Permite revisar e editar e exporta tudo para `.xlsx`.

## `> design`

```diff
+ fase 1 = SOMENTE LEITURA — nada é alterado no marketplace
+ cache local em SQLite (rápido e reprocessável)
+ segredos em .env, fora do versionamento (.env.example incluso)
+ testes com pytest
! fase 2: aplicar correções aprovadas via API
```

## `> stack`

`Python` · `FastAPI` · `Uvicorn` · `httpx` · `SQLite` · `openpyxl` · `Anthropic SDK` · `pytest`

---

<sub>🔒 vitrine · código privado porque é ferramenta interna de operação.</sub>
