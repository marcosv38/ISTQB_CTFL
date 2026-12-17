# Tutor e Treinador CTFL 4.0 com Claude

Prompts para montar dois assistentes de estudo no **Claude (Projetos)** para a certificação **ISTQB® Certified Tester Foundation Level (CTFL) v4.0**, em português do Brasil:

- **Tutor CTFL**: monta o plano de estudos, explica o Syllabus, consulta o glossário e conduz a prática com os **Exames de Exemplo A e B oficiais**.
- **Treinador CTFL**: gera **questões inéditas baseadas apenas no Syllabus** e direciona o treino para os seus pontos fracos, usando um registro de desempenho que é atualizado a cada sessão.

O repositório também traz **5 simulados gerados (230 questões)** que eu fiz e respondi durante os estudos. Veja [Questões geradas](#questões-geradas).

> **Aviso:** este é um projeto pessoal de estudo, sem vínculo com o ISTQB® ou o BSTQB. ISTQB® é marca registrada do International Software Testing Qualifications Board. As questões geradas **não são oficiais**.

---

## Os dois assistentes

| | Tutor CTFL | Treinador CTFL |
|---|---|---|
| **Para quê** | Plano de estudos, explicações do Syllabus, glossário, prática e simulados com os exames oficiais | Treino adaptativo com questões novas focadas nos seus erros |
| **Base de conhecimento** | Syllabus + glossário + Exames A e B (questões e respostas) | **Somente o Syllabus** (+ registro de desempenho) |
| **Cria questões novas?** | Não. Usa só as questões oficiais dos Exames A e B | Sim, sempre ligadas a um objetivo de aprendizagem e a um trecho do Syllabus |
| **Como "lembra" de você** | Conversas e documentos do projeto | Arquivo `registro_de_desempenho.md` |
| **Prompt** | [`prompts/tutor-ctfl.md`](prompts/tutor-ctfl.md) | [`prompts/treinador-ctfl.md`](prompts/treinador-ctfl.md) |

Os dois seguem a mesma regra central: **o Syllabus é a autoridade máxima**. Nenhum deles usa conhecimento externo nem versões anteriores do Syllabus (ex.: 3.1), e toda explicação ou correção cita a seção correspondente.

---

## Estrutura do repositório

```
.
├── README.md
├── prompts/
│   ├── tutor-ctfl.md                  # instruções do projeto Tutor CTFL
│   └── treinador-ctfl.md              # instruções do projeto Treinador CTFL
├── templates/
│   └── registro_de_desempenho.md      # modelo do registro usado pelo Treinador
└── Questões geradas/                  # simulados gerados (não oficiais)
    ├── Simulado gerado CTFL 4.0 — 40 questões v1.pdf
    ├── Simulado gerado CTFL 4.0 — 2º simulado (40 questões).pdf
    ├── Simulado gerado CTFL 4.0 — 3º simulado (40 questões).pdf
    ├── Simulado gerado CTFL 4.0 — 4º simulado (Cap. 4 e 5, 50 questões).pdf
    └── Simulado gerado CTFL 4.0 — 5º simulado (Cap. 1 a 3, 60 questões).pdf
```

> Os arquivos da base de conhecimento (Syllabus, glossário e exames de exemplo oficiais) **não estão no repositório**, por motivos legais. Veja [Base de conhecimento](#base-de-conhecimento) para saber onde obtê-los.

---

## Como usar

### 1. Tutor CTFL

1. Crie um projeto no Claude (ex.: "CTFL - Tutor").
2. Cole o conteúdo de [`prompts/tutor-ctfl.md`](prompts/tutor-ctfl.md) nas instruções do projeto.
3. Baixe nas fontes oficiais os **6 arquivos** listados em [Base de conhecimento](#base-de-conhecimento) e adicione-os à base de conhecimento do projeto **com os nomes indicados**, porque o prompt se refere a eles pelo nome.
4. Abra uma conversa. Se você não fizer um pedido específico, o tutor se apresenta e oferece:
   1. Montar um plano de estudos
   2. Estudar um capítulo ou tema do Syllabus
   3. Consultar um termo do glossário
   4. Praticar com questões dos Exames A e B

**Dicas:**
- Para o plano de estudos, o tutor pergunta a data da prova, quantas horas você tem por semana e sua experiência com teste. O plano segue a ordem do Syllabus e distribui as sessões conforme o tempo de estudo indicado para cada capítulo.
- Reserve **um exame inteiro (ex.: Exame B) para o simulado final** e use o outro na prática por capítulo. Assim o resultado do simulado mede de verdade o que você aprendeu.
- Na prática, escolha entre **modo estudo** (correção após cada questão) e **modo prova** (correção no final). Cada correção traz o gabarito oficial, a justificativa do arquivo de respostas, o objetivo de aprendizagem, o nível K e a seção do Syllabus para revisar.

### 2. Treinador CTFL

1. Crie **outro projeto**, separado do Tutor (ex.: "CTFL - Treinador").
2. Cole o conteúdo de [`prompts/treinador-ctfl.md`](prompts/treinador-ctfl.md) nas instruções do projeto.
3. Adicione à base de conhecimento **somente o Syllabus** (`syllabus_ctfl_4.0br.pdf`, baixado na fonte oficial).
   - *Por que só o Syllabus?* Para que todas as questões venham do Syllabus e o agente não copie questões dos exames oficiais.
4. *(Opcional)* Para começar já com o seu histórico, preencha o [`templates/registro_de_desempenho.md`](templates/registro_de_desempenho.md), anexe-o na primeira conversa e peça: *"crie o documento registro_de_desempenho.md no projeto com este conteúdo"*. Sem registro, o Treinador propõe um **diagnóstico** inicial (cerca de 15 questões).
5. Peça *"treinar pontos fracos"*, *"diagnóstico"*, *"treinar o capítulo 4"* ou *"simulado gerado"*.

**Como o Treinador aprende com seus erros:**
- Cada erro é classificado por objetivo de aprendizagem e por **padrão de erro**: P1 palavra certa ligada ao elemento errado; P2 sentido "de mercado" × sentido do Syllabus; P3 sequência ou momento; P4 formulação literal (K1); P5 cálculo (K3); P6 armadilha de "NÃO"/"MENOS"; P7 quantidade de opções; P8 metade certa e metade errada.
- Cada lote de 10 questões tem cerca de **60% de objetivos fracos**, 25% de objetivos pouco praticados e 15% de revisão dos fortes.
- Um objetivo sai da lista de fracos só depois de **3 acertos seguidos** em questões diferentes.
- Ao fim de cada lote, o registro é atualizado:
  - se a conversa puder editar documentos do projeto, **o próprio agente grava** o `registro_de_desempenho.md`;
  - se não puder, ele entrega o texto completo e **você substitui o arquivo** na base de conhecimento.

> O Claude não guarda nada automaticamente entre conversas. O registro de desempenho é a "memória" do Treinador: mantenha-o atualizado.

---

## Base de conhecimento

> ⚠️ **Por motivos legais, não fiz o upload do Syllabus, dos exames de exemplo oficiais nem do glossário neste repositório.** Esses documentos são do ISTQB® (veja [Direitos autorais](#direitos-autorais)) e são disponibilizados gratuitamente nas fontes oficiais abaixo. Baixe-os e adicione-os ao seu projeto no Claude.

| Arquivo | Conteúdo | Usado por | Fonte oficial |
|---|---|---|---|
| `syllabus_ctfl_4.0br.pdf` | Syllabus CTFL 4.0 em português (documento principal) | Tutor e Treinador | [ISTQB](https://www.istqb.org/certifications/certified-tester-foundation-level) / [BSTQB](https://bstqb.org.br) |
| `search_result_17112026.pdf` | Exportação de busca no Glossário ISTQB® | Tutor | [glossary.istqb.org](https://glossary.istqb.org) |
| `ISTQB_CTFL_v4.0_Sample-Exam-A-Questions_v1.7BR.pdf` | Exame de Exemplo A: questões | Tutor | [ISTQB](https://www.istqb.org/certifications/certified-tester-foundation-level) / [BSTQB](https://bstqb.org.br) |
| `ISTQB_CTFL_v4.0_Sample-Exam-A-Answers_v1.7BR.pdf` | Exame de Exemplo A: gabarito e justificativas | Tutor | idem |
| `ISTQB_CTFL_v4.0_Sample-Exam-B-Questions_v1.7BR.pdf` | Exame de Exemplo B: questões | Tutor | idem |
| `ISTQB_CTFL_v4.0_Sample-Exam-B-Answers_v1.7BR.pdf` | Exame de Exemplo B: gabarito e justificativas | Tutor | idem |

**Ao salvar os arquivos, use os nomes da tabela.** Se preferir outros nomes, atualize a tabela "BASE DE CONHECIMENTO" em `prompts/tutor-ctfl.md`.

Sobre o glossário: o arquivo usado aqui é um PDF com os termos do Glossário ISTQB® gerado a partir de uma busca no site oficial. Consulte os termos em [glossary.istqb.org](https://glossary.istqb.org) e salve-os em PDF.

Os exames de exemplo v1.7BR (1º de abril de 2025) se declaram compatíveis com o Syllabus 4.0.1.

---

## Questões geradas

Simulados com questões geradas a partir do Syllabus, que eu fiz e respondi durante a preparação. Servem como prática extra depois dos Exames A e B oficiais.

| Simulado | Escopo | Questões |
|---|---|---|
| [1º simulado](<Questões geradas/Simulado gerado CTFL 4.0 — 40 questões v1.pdf>) | Completo | 40 |
| [2º simulado](<Questões geradas/Simulado gerado CTFL 4.0 — 2º simulado (40 questões).pdf>) | Completo | 40 |
| [3º simulado](<Questões geradas/Simulado gerado CTFL 4.0 — 3º simulado (40 questões).pdf>) | Completo | 40 |
| [4º simulado](<Questões geradas/Simulado gerado CTFL 4.0 — 4º simulado (Cap. 4 e 5, 50 questões).pdf>) | Capítulos 4 e 5 | 50 |
| [5º simulado](<Questões geradas/Simulado gerado CTFL 4.0 — 5º simulado (Cap. 1 a 3, 60 questões).pdf>) | Capítulos 1 a 3 | 60 |
| **Total** | | **230** |

**Como aproveitar melhor:**
- Use os simulados completos (1º a 3º) para medir o desempenho geral, e o 4º e o 5º para reforçar capítulos específicos.
- As questões **não são oficiais** e podem conter erros. Em caso de dúvida sobre um gabarito, confira a seção correspondente do Syllabus, que é sempre a referência final.

---

## Fluxo de estudo sugerido

1. **Tutor:** montar o plano de estudos.
2. **Tutor:** estudar capítulo por capítulo e praticar com as questões do **Exame A** ligadas a cada objetivo de aprendizagem.
3. **Tutor:** refazer as questões erradas e revisar as seções indicadas.
4. **Tutor:** fazer o **Exame B** completo como simulado inédito.
5. **Treinador:** treinar em lotes adaptativos nos pontos fracos até a data da prova.
6. **Prática extra:** resolver os simulados da pasta [`Questões geradas/`](#questões-geradas).

---

## Problemas conhecidos nos materiais traduzidos (BR)

Encontrados durante os estudos. Ajudam a não se confundir com erros de tradução:

**Exame B**
- No arquivo de respostas, as alternativas **erradas** também aparecem como "está correto" (o original provavelmente dizia "is not correct"). Guie-se pelo **gabarito** e pelo conteúdo da justificativa.
- Q2: as alternativas b) e d) têm o mesmo texto.
- Q11: o enunciado traz "orientada a testes (TDD)" e acaba entregando a resposta. O objetivo FL-2.1.3 trata de abordagens que **priorizam o teste**.
- Q16: a alternativa d) está cortada no início.
- Q18: "avaliações" significa **revisões**; o item B está truncado; "Escriba" e "Secretário" correspondem ao **Relator (registrador)** do Syllabus.
- Q23: a justificativa usa rótulos E1–E5 que não aparecem na figura da questão.
- Q32: o TC3 aparece sem a letra do produto (é o produto A).
- Q34: aceite e transferência são chamados de "atividades de mitigação", mas o Syllabus 5.2.4 os trata como opções de resposta ao risco **distintas** da mitigação.

**Exame A**
- Q21: enunciado truncado. Q31: alternativa e) truncada.
- Q17: a justificativa diz que walkthroughs exigem moderador, o que diverge do Syllabus 3.2.4.
- A4: a justificativa chama a carta de teste de "plano de teste".

**Syllabus e glossário**
- Aceite do risco, transferência do risco e plano de contingência só são citados na seção 5.2.4, sem definição no Syllabus nem no glossário.
- "Burndown" não aparece no glossário. É citado na seção 5.3.3.

---

## Limitações

- O Claude pode errar. Por isso, os dois prompts exigem a citação do trecho e da seção do Syllabus em cada explicação ou correção: confira sempre.
- As questões geradas (pelo Treinador ou da pasta `Questões geradas/`) são material de apoio e **não substituem** os exames de exemplo oficiais.
- Número de questões, duração e nota de aprovação da prova **não constam** nos materiais. Consulte os canais oficiais do ISTQB/BSTQB.

---

## Direitos autorais

O Syllabus, o Glossário e os Exames de Exemplo são © International Software Testing Qualifications Board (ISTQB®). O aviso de direitos autorais dos exames de exemplo diz:

> "Trechos deste documento podem ser copiados para uso não comercial, desde que a fonte seja citada."
>
> "Qualquer outra utilização deste exame de amostra é proibida sem a prévia autorização por escrito do ISTQB®."

Por isso, esses documentos **não são redistribuídos** neste repositório: baixe-os nas fontes oficiais. Os prompts deste repositório não incluem conteúdo dos documentos do ISTQB®. As questões da pasta `Questões geradas/` são material próprio e não oficial.
