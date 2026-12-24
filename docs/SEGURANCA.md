# Segurança

## Princípios

1. **Os documentos não saem do computador.** Leitura, conversão, anonimização e reidentificação rodam no navegador.
2. **O navegador bloqueia a saída.** A página tem uma política de segurança (CSP) que só permite conexão com `127.0.0.1` e `localhost`, ou seja, com o próprio computador.
3. **IA só local.** Qualquer outro endereço de IA é recusado, mesmo que alguém o digite em Configurações.
4. **A chave fica com você.** Ela nunca vai junto com o texto anonimizado.
5. **A revisão é humana.** A ferramenta reduz o risco, mas não o elimina.

## O que fica onde

| Dado | Onde fica | Observação |
|---|---|---|
| Documento original | No seu disco | A página lê o arquivo e não faz cópia |
| Texto anonimizado | Na memória da página e no arquivo que você baixar | É este o texto para usar na IA |
| Chave (rótulo e dado real) | Na memória da página e no `.json` que você baixar | Some ao fechar a página. O arquivo não tem senha |
| Configuração da IA | No armazenamento do navegador | Só endereço, modelo e tamanho do trecho |
| Trechos enviados à IA local | No LM Studio, no próprio computador | Desligue o registro de conteúdo: [LM_STUDIO.md](LM_STUDIO.md) |

A data em que o arquivo foi gerado não entra no texto, porque ajudaria a descobrir a data real de D0.

## A IA local

- Só **acrescenta** itens à lista. Não retira nada do que as regras acharam.
- Um item só é aceito se **aparecer de fato** no trecho lido.
- Se ela apontar algo que continuou no texto, o item aparece em **"Possíveis nomes que ficaram visíveis"**, para você decidir.
- A resposta vem num formato fixo, e termos clínicos são descartados.

## Bibliotecas embutidas

Os leitores de PDF (pdf.js 3.11.174) e de Word (mammoth 1.8.0) são cópias oficiais. Antes de executar cada um, a página calcula o SHA-512 e compara com o publicado pelo cdnjs. Se houver diferença, o leitor não roda. O pdf.js é executado com `isEvalSupported: false`, por causa da falha CVE-2024-4367.

| Biblioteca | SHA-512 esperado (base64) |
|---|---|
| `pdf.min.js` | `q+4liFwdPC/bNdhUpZx6aXDx/h77yEQtn4I1slHydcbZK34nLaR3cAeYSJshoxIOq3mjEf7xJE8YWIUHMn+oCQ==` |
| `pdf.worker.min.js` | `BbrZ76UNZq5BhH7LL7pn9A4TKQpQeNCHOo65/akfelcIBbcVvYWOFQKPXIrykE3qZxYjmDX573oa4Ywsc7rpTw==` |
| `mammoth.browser.min.js` | `wuWo/cLB9W5BsZeyTYLuiTwr+FDlvjQC7C6atr+To7Jk92XHWI7WsImJZiruw7C9bnc8Zg7N0ncQI2Q/B4PQYw==` |

## O que a ferramenta não resolve

- **Identificação pelo contexto.** Doença rara numa cidade pequena, cargo público ou fato noticiado.
- **Imagens.** Radiografia, foto e PDF digitalizado não são lidos e costumam trazer o nome impresso.
- **Dados atípicos.** Apelidos, nomes raros, texto todo em minúsculas, erros de digitação.
- **Computador comprometido.** Vírus ou acesso remoto indevido.
- **Guarda da chave.** Quem tiver a chave e o texto consegue voltar aos dados reais.

## Boas práticas

1. Leia a prévia inteira antes de enviar.
2. Envie à IA só o trecho necessário para a pergunta, e não o prontuário completo.
3. Guarde a chave em pasta protegida, longe do texto anonimizado, e apague-a quando não precisar mais.
4. Veja nas configurações da IA que você usa se as conversas podem servir para treinar modelos, e desligue essa opção.
5. Confira a resposta da IA. Ela pode errar conduta, dose e diagnóstico.
6. Em clínica ou hospital, siga a política de proteção de dados da instituição.

## Relatar um problema

Descreva a falha **sem dados reais**. Troque nomes e números por equivalentes fictícios no mesmo formato.
