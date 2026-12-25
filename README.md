# Anonimizador Saúde

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25614400.svg)](https://doi.org/10.5281/zenodo.25614400)

**Tira do prontuário o que identifica o paciente, no seu próprio computador, antes de você usar qualquer IA na nuvem.**

Feito para dentistas, médicos, psicólogos, enfermeiros, fisioterapeutas e outros profissionais de saúde que querem ajuda de uma IA para estudar um caso, resumir uma evolução ou redigir um relatório, sem entregar a ela os dados do paciente.

É um único arquivo HTML. Abre com dois cliques no Chrome ou no Edge, funciona sem internet, sem conta e sem instalação. Nasceu do [Anonimizador Local com IA](https://github.com/jardimadv-maker/anonimizador-local-ia), feito para a área jurídica.

**Baixar:** [Anonimizador_Saude.html](https://github.com/jardimadv-maker/anonimizador-saude-local-ia/releases/latest/download/Anonimizador_Saude.html)

**Texto de apresentação:** [Do prontuário ao Markdown](https://doi.org/10.5281/zenodo.25614544) (4 páginas, em PDF), que explica o que é o Markdown e mostra o programa em funcionamento.

> **Versão 0.1.0, de teste.** Foi testada só com documentos fictícios. Antes de usar com um caso real, confira a prévia inteira. Nenhuma ferramenta automática pega tudo.

## O que ele faz

- **Converte** PDF, Word (.docx), HTML, TXT e MD em **Markdown** ou texto simples. Também aceita texto colado.
- **Troca** cada dado por um rótulo numerado, sempre o mesmo para o mesmo dado: `[PACIENTE 1]`, `[FAMILIAR 1]`, `[PROFISSIONAL 1]`, `[CNS 1]`, `[CRO 1]`.
- **Preserva o que interessa à clínica:** idade, sinais vitais, doses, resultados de exames, dentes, CID e nomes de doenças, escalas e sinais (Parkinson, Glasgow, Angle).
- **Transforma datas em dias contados:** a data mais antiga vira `[DATA D0]`, e as outras, `[DATA D+12]`, `[DATA D+40]`. A IA entende a sequência do caso sem saber quando ele aconteceu.
- **Troca a data de nascimento pela idade.** A partir de 90 anos, aparece só "90 anos ou mais".
- **Avisa** sobre nomes que podem ter ficado visíveis e sobre trechos que identificam pelo contexto (profissão, acidente noticiado, caso raro).
- **Desfaz:** cole a resposta da IA na aba **Reidentificar**, e os rótulos voltam a ser os dados reais, no seu computador.

Exemplo com dados fictícios:

| Antes | Depois |
|---|---|
| Paciente Fulana de Tal, DN 15/06/1980, dor no dente 36. | Paciente [PACIENTE 1], DN [DATA DE NASCIMENTO 1] (idade calculada: 44 anos), dor no dente 36. |
| Atendida em 20/06/2024 pela Dra. Sicrana, CRO/RS 00000. | Atendida em [DATA D0] pela Dra. [PROFISSIONAL 1], [CRO 1]. |
| Retorno em 02/07/2024. PA 120/80. | Retorno em [DATA D+12]. PA 120/80. |

A lista completa do que é ocultado está em [docs/O_QUE_OCULTA.md](docs/O_QUE_OCULTA.md).

## Como usar

1. Baixe o [Anonimizador_Saude.html](https://github.com/jardimadv-maker/anonimizador-saude-local-ia/releases/latest/download/Anonimizador_Saude.html) e abra com dois cliques.
2. Arraste os arquivos ou cole o texto.
3. Se os documentos forem do mesmo paciente, marque **"Juntar tudo num único pacote"**.
4. Clique em **Processar**.
5. **Confira:**
   - em **"Possíveis nomes que ficaram visíveis"**, marque o que deve sair;
   - em **"Trechos que podem identificar pelo contexto"**, veja se algum fato aponta a pessoa e, se for o caso, copie o termo para **"Outros termos para ocultar"**;
   - em **"Conferir o que foi ocultado"**, marque "Manter visível" se um termo clínico tiver sido escondido por engano;
   - leia a **prévia inteira**.
6. Baixe o resultado e a **chave (.json)**. A chave contém os dados verdadeiros: guarde-a em local seguro e nunca a envie à IA.

Para treinar sem risco, use os documentos fictícios da pasta [exemplos](exemplos).

## IA local (opcional, recomendada)

Sem IA, a ferramenta usa regras. Com um modelo rodando no seu computador, pelo [LM Studio](https://lmstudio.ai), ela faz uma segunda leitura e acha apelidos, nomes raros, empresas e lugares que as regras não conhecem.

No Windows: instale o LM Studio, abra uma vez e rode o [Configurar_IA_Local.bat](https://github.com/jardimadv-maker/anonimizador-saude-local-ia/releases/latest/download/Configurar_IA_Local.bat). O selo no topo da página deve mostrar **"IA local: conectada"**.

- Passo a passo manual, também para Mac e Linux: [docs/LM_STUDIO.md](docs/LM_STUDIO.md)
- Computador e modelos: [docs/HARDWARE_E_MODELOS.md](docs/HARDWARE_E_MODELOS.md)

## Limitações

- **Não lê imagem.** PDF digitalizado, foto de prontuário, radiografia e letra de mão ficam de fora. A página avisa quando uma folha do PDF não tem texto. Não envie a imagem original à IA: o nome do paciente costuma estar impresso nela.
- **Pode deixar passar algum dado**, sobretudo em texto todo em minúsculas, nome raro ou apelido.
- **Tabelas:** os dados são ocultados pelo título da coluna ou da linha ("Nome", "RG", "Nascimento"...). Nomes sob outros títulos podem continuar visíveis; confira a lista "Possíveis nomes que ficaram visíveis".
- **O contexto pode identificar.** Doença rara, cargo público ou acidente noticiado apontam a pessoa mesmo sem nome.
- **Pode esconder um termo clínico por engano.** É só marcar "Manter visível" e refazer.
- **Arquivo .doc (Word antigo) não é aceito.** Salve como .docx.
- **Não é prontuário eletrônico nem produto para diagnóstico.**

## Sigilo e normas

- **LGPD (Lei 13.709/2018):** dado de saúde é dado pessoal **sensível** (art. 5º, II), com regras próprias de tratamento (art. 11).
- **É pseudonimização, não anonimização definitiva.** Como você guarda a chave, consegue voltar aos dados reais. Para você, o material continua sendo dado pessoal (arts. 12 e 13, § 4º).
- **Dentistas:** o Código de Ética Odontológica (Resolução CFO 118/2012, art. 14) trata como infração revelar fato sigiloso sem justa causa e fazer referência a casos clínicos identificáveis, com as exceções que ele próprio prevê.
- **Médicos:** a Resolução CFM 2.454/2026, sobre IA na medicina, só admite compartilhar dados pessoais com a IA quando for estritamente necessário (art. 6º, § 1º), proíbe usar IA sem padrões mínimos de segurança (art. 6º, § 3º) e manda registrar no prontuário o uso de IA como apoio à decisão (art. 4º, V).
- **Outras profissões:** consulte o código de ética e as normas do seu conselho.

Usar esta ferramenta não dispensa essas obrigações nem as regras da sua instituição.

## Segurança em resumo

- Os documentos não saem do computador. O próprio navegador bloqueia conexões da página com qualquer endereço que não seja o do seu computador.
- A IA só pode ser a local. Endereços externos são recusados.
- A chave fica na memória da página e no arquivo que você baixar. Ela **não tem senha**: guarde-a em pasta protegida e fora de nuvem compartilhada.

Detalhes: [docs/SEGURANCA.md](docs/SEGURANCA.md).

## Testes

A página [testes/testes.html](testes/testes.html) roda 58 casos fictícios. As instruções estão no topo dela.

## Achou um erro?

Abra um relato em [Issues](https://github.com/jardimadv-maker/anonimizador-saude-local-ia/issues), sempre com **dados inventados**. A página é pública: nunca cole ali trecho de prontuário, exame ou qualquer dado de paciente.

## Como citar

JARDIM, Daniel Fleischer. **Anonimizador Saúde**. Versão 0.1.0. Zenodo, 2026. Software. DOI: [10.5281/zenodo.25614400](https://doi.org/10.5281/zenodo.25614400).

Texto de apresentação: JARDIM, Daniel Fleischer. **Do prontuário ao Markdown**: um conversor e anonimizador local para a saúde. Zenodo, 2026. Preprint. DOI: [10.5281/zenodo.25614544](https://doi.org/10.5281/zenodo.25614544).

## Uso de IA no desenvolvimento

Código escrito com assistência de IA (Claude), sob direção e revisão do autor.

## Aviso

Ferramenta de apoio, fornecida no estado em que se encontra, sem garantias, nos termos da licença. Não garante anonimização completa e não substitui a orientação do seu conselho profissional nem aconselhamento jurídico. Quem compartilha o material responde pela revisão.

## Autor

Daniel Fleischer Jardim, advogado (OAB/RS 55.402), Porto Alegre.

- ORCID: [0009-0004-8222-5306](https://orcid.org/0009-0004-8222-5306)
- LinkedIn: [daniel-fleischer-jardim-426604314](https://www.linkedin.com/in/daniel-fleischer-jardim-426604314/)
- Página do autor: [jardimadv-maker.github.io](https://jardimadv-maker.github.io/)

## Licença

Copyright 2026 Daniel Fleischer Jardim. [Licença Apache 2.0](LICENSE).

Inclui, sem modificação, [pdf.js](https://github.com/mozilla/pdf.js) 3.11.174 (Apache 2.0) e [mammoth.js](https://github.com/mwilliamson/mammoth.js) 1.8.0 (BSD 2-Clause). Veja [NOTICE](NOTICE) e [TERCEIROS.md](TERCEIROS.md).
