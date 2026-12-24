# O que é ocultado

Tudo vem marcado por padrão. Você pode desmarcar qualquer grupo em **Opções**.

| Grupo | O que entra | Como aparece |
|---|---|---|
| Pessoas | Paciente, familiares, acompanhantes, testemunhas; iniciais depois de "paciente" | `[PACIENTE 1]`, `[FAMILIAR 1]`, `[NOME 1]` |
| Profissionais | Nome e registro: CRM, CRO, COREN, CREFITO, CRP, CRF, CRN, CRBM, RQE e outros | `[PROFISSIONAL 1]`, `[CRO 1]` |
| Documentos | CPF; RG, CNH, PIS/NIS, passaporte, título de eleitor, CTPS | `[CPF 1]`, `[RG 1]` |
| Cartão SUS | CNS, com ou sem a palavra ao lado (confere o dígito verificador) | `[CNS 1]` |
| Convênio | Número da carteirinha | `[CARTEIRINHA 1]` |
| Registros | Prontuário, atendimento, guia, pedido, laudo, AIH, amostra, número de série; qualquer número solto com 9 dígitos ou mais | `[REGISTRO 1]`, `[SERIE 1]`, `[NUMERO 1]` |
| Contato | Telefone e e-mail | `[TELEFONE 1]`, `[EMAIL 1]` |
| Endereço | Rua, número, complemento e CEP | `[ENDERECO 1]`, `[CEP 1]` |
| Lugar | Cidade, bairro, naturalidade, procedência. O estado (UF) fica | `[LOCAL 1]` |
| Instituições | Hospital, clínica, laboratório, UBS, escola, empresa, CNPJ, CNES | `[ESTABELECIMENTO 1]`, `[EMPRESA 1]` |
| Nascimento | Data de nascimento, trocada pela idade; idades de 90 anos ou mais | `[DATA DE NASCIMENTO 1]`, `[IDADE 90+ 1]` |
| Datas | Dia, mês e ano. Um ano sozinho ("em 2015") fica | `[DATA D+12]`, `[DATA M+3]`, `[DATA SEM ANO 1]` |
| Acesso | Links, IP, usuário, senha e código de acesso a exames | `[LINK 1]`, `[CODIGO DE ACESSO 1]` |
| Outros | Placa de veículo, conta bancária e Pix numérico | `[PLACA 1]`, `[CONTA 1]` |

## O que fica visível de propósito

Idade até 89 anos, sexo, profissão, estado (UF), sinais vitais, resultados e faixas de referência, doses, medicamentos, CID, códigos TUSS, dentes, horários, anos isolados e nomes de doenças, sinais, escalas e técnicas.

Profissão, religião e etnia podem ter peso clínico, por isso não são escondidas. A página aponta esses trechos, e a decisão é sua.

## Como as datas funcionam

A data mais antiga do documento vira **D0**. As demais contam os dias a partir dela: `[DATA D+12]` é 12 dias depois. Quando só há mês e ano, a conta é em meses: `[DATA M+3]`.

Documentos processados separadamente têm cada um o seu D0. Para manter a mesma linha do tempo, use o **pacote único**.

## De onde veio a lista

A lista brasileira foi montada a partir dos campos comuns em prontuários, guias e laudos e comparada com os 18 identificadores do método *Safe Harbor*, da norma americana HIPAA ([orientação oficial, em inglês](https://www.hhs.gov/hipaa/for-professionals/special-topics/de-identification/index.html)). É de lá a ideia de agrupar idades acima de 89 anos e de retirar dia e mês das datas.

É só uma referência. A HIPAA não vale no Brasil, e esta ferramenta **não** é certificada por ela.

Dois itens dessa lista dependem de você, porque a ferramenta não lê imagem: fotos do rosto e dados biométricos.
