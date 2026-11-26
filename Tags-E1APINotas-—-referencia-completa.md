# Tags da E1 API — Referência Completa

Documento de referência para integração via dialeto JSON da API E1. Contém as novas tags suportadas pelo Hub (incluindo a Reforma Tributária e alterações recentes) e o catálogo completo de campos mapeados.

---

## Sumário Rápido

- [1. Tags Novas — Extensões da Reforma Tributária e ICMS](#1-tags-novas--extensões-da-reforma-tributária-e-icms)
  - [Regras de Negócio e Homologação SEFAZ](#regras-de-negócio-e-homologação-sefaz)
  - [Exemplo de Payload com Tags Novas](#exemplo-de-payload-com-tags-novas)
- [2. Lista Completa de Tags Disponíveis](#2-lista-completa-de-tags-disponíveis)
  - [Identificação e Partes (`ide`, `emit`, `dest`, `retirada`, `entrega`, `autXML`, `avulsa`)](#ide)
  - [Itens e Produtos (`det[].prod`, `det[].infAdProd`, `det[].obsItem`, etc.)](#detprod)
  - [Tributação dos Itens (`ICMS`, `IPI`, `PIS`, `COFINS`, `ISSQN`, `II`, `ub01_IS`, `ub12_IBSCBS`, etc.)](#detimpostoicms)
  - [Totais, Cobrança, Transporte e Pagamento (`total`, `cobr`, `pag`, `transp`)](#total)
  - [Informações Adicionais e Parâmetros (`infAdic`, `infRespTec`, `infIntermed`, `paramsPDF`, `NFCe`)](#infadic)

---

## 1. Tags Novas — Extensões da Reforma Tributária e ICMS

> [!IMPORTANT]
> **Janela de Ativação (Gate de Data: 14/12/2026):**  
> Os campos das NTs 2026.005 e 2026.008 só serão inseridos no XML a partir desta data, mesmo que sejam enviados antes na requisição JSON. O controle de montagem e liberação é gerenciado pelo motor fiscal de emissão.

> [!TIP]
> **Onde informar no JSON:**  
> Adicione as tags dentro da estrutura padrão da nota (`NFCe.json.infNFe`). A coluna **Onde informar** indica o grupo correspondente (exemplo: `det[].prod` fica dentro dos dados do produto no item).

| Tag | Onde informar | Norma | Descrição e Observações |
| :--- | :--- | :--- | :--- |
| `vUnComLiq` | `det[].prod` | NT 2026.008 | Valor unitário líquido do item. |
| `vProdLiq` | `det[].prod` | NT 2026.008 | Valor líquido total do item. |
| `vProdLiqTot` | `total.ICMSTot` | NT 2026.008 | Soma dos valores líquidos dos itens (calculado e gerado automaticamente pelo Hub). |
| `cAtivSN` | `det[].prod` | NT 2026.005 | Código de atividade do Simples Nacional por item. Enum fechado: `{"01", "02", "03", "04", "90"}`. Requer **2 caracteres** numéricos (ex.: `"03"`; valores com 1 dígito são rejeitados, mas o Hub completa com zero à esquerda se necessário). Também aceito na raiz do item (`det[]`) e em `det[].imposto`. |
| `tpRegimeIBSCBS` | `emit` | NT 2026.005 | Regime de apuração do IBS/CBS do emitente (`1` a `4`). Dado cadastral: enviado no nó do emitente (`emit`), não no item. |
| `gTribSN` | `det[].imposto.IBSCBS` | NT 2026.005 | Grupo de tributação do Simples Nacional (agrupa `gIBSSN` e `gCBSSN`). |
| `gIBSSN` | `det[].imposto.IBSCBS.gTribSN` | NT 2026.005 | Subgrupo de IBS do Simples Nacional. |
| `pIBSSN` | `det[].imposto.IBSCBS.gTribSN.gIBSSN` | NT 2026.005 | Alíquota de IBS do Simples Nacional. |
| `vIBSSN` | `det[].imposto.IBSCBS.gTribSN.gIBSSN` | NT 2026.005 | Valor monetário de IBS do Simples Nacional. |
| `gCBSSN` | `det[].imposto.IBSCBS.gTribSN` | NT 2026.005 | Subgrupo de CBS do Simples Nacional. |
| `pCBSSN` | `det[].imposto.IBSCBS.gTribSN.gCBSSN` | NT 2026.005 | Alíquota de CBS do Simples Nacional. |
| `vCBSSN` | `det[].imposto.IBSCBS.gTribSN.gCBSSN` | NT 2026.005 | Valor monetário de CBS do Simples Nacional. |
| `ICMSPrevistoPagtoAntecip` | `det[].imposto.ICMS` | Legislação Estadual / ICMS previsto | Ramo da `xs:choice` do ICMS. **Substitui** o grupo convencional de CST/CSOSN: o item é gerado sem `orig`, sem `CST` e sem `CSOSN`. |
| `vICMSPrevisto` | `det[].imposto.ICMS.ICMSPrevistoPagtoAntecip` | Legislação Estadual / ICMS previsto | Valor do ICMS previsto (permite informar `0.00`). |

### Regras de Negócio e Homologação SEFAZ

> [!WARNING]
> **Atenção ao uso de `ICMSPrevistoPagtoAntecip`:**  
> O grupo `ICMSPrevistoPagtoAntecip` é a última alternativa da regra `xs:choice` do elemento `<ICMS>` no schema da SEFAZ, **substituindo** integralmente os grupos normais de CST/CSOSN (o item não contém `orig`, `CST` nem `CSOSN`).  
> ⚠️ **Comportamento observado em emissão real na SEFAZ SP (NFC-e com CFOP 5102):**  
> Retorna **Rejeição 966** (*"Obrigatório o preenchimento da origem da mercadoria"*). Embora o XML seja estruturado estritamente conforme o schema XSD, o validador estadual ainda exige `orig` nesta operação. Utilize este grupo exclusivamente nas operações específicas de fornecimento futuro amparadas pela respectiva regra estadual.

### Exemplo de Payload com Tags Novas

Exemplo ilustrativo de como estruturar um item (`det[]`) com os campos de valores líquidos e tributação do Simples Nacional para IBS/CBS:

```json
{
  "NFCe": {
    "json": {
      "infNFe": {
        "emit": {
          "CNPJ": "00000000000191",
          "tpRegimeIBSCBS": "1"
        },
        "det": [
          {
            "nItem": 1,
            "prod": {
              "cProd": "PROD001",
              "xProd": "Exemplo Produto Reforma Tributaria",
              "CFOP": "5102",
              "qCom": "1.0000",
              "vUnCom": "100.00",
              "vProd": "100.00",
              "vUnComLiq": "95.00",
              "vProdLiq": "95.00",
              "cAtivSN": "01"
            },
            "imposto": {
              "IBSCBS": {
                "gTribSN": {
                  "gIBSSN": {
                    "pIBSSN": "0.10",
                    "vIBSSN": "0.10"
                  },
                  "gCBSSN": {
                    "pCBSSN": "0.90",
                    "vCBSSN": "0.90"
                  }
                }
              }
            }
          }
        ]
      }
    }
  }
}
```

---

## 2. Lista Completa de Tags Disponíveis

Abaixo está o catálogo de todas as tags e propriedades suportadas na árvore JSON da API E1.

> [!NOTE]
> **Identificadores `ub01_`, `ub12_` (Reforma Tributária):**  
> Na lista detalhada de impostos, grupos iniciados com `ub` (como `ub01_IS` e `ub12_IBSCBS`) representam os nós correspondentes aos identificadores técnicos da NT 2026.005. O Hub aceita o mapeamento tanto na estrutura simplificada (`det[].imposto.IBSCBS...`) quanto nos identificadores do leiaute da NT.


### `Id`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.Id` | texto |

### `autXML[]`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.autXML[].CNPJ` | texto |
| `NFCe.json.infNFe.autXML[].CPF` | texto |

### `avulsa`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.avulsa.CNPJ` | texto |
| `NFCe.json.infNFe.avulsa.UF` | texto |
| `NFCe.json.infNFe.avulsa.dEmi` | texto |
| `NFCe.json.infNFe.avulsa.dPag` | texto |
| `NFCe.json.infNFe.avulsa.fone` | texto |
| `NFCe.json.infNFe.avulsa.matr` | texto |
| `NFCe.json.infNFe.avulsa.nDAR` | texto |
| `NFCe.json.infNFe.avulsa.repEmi` | texto |
| `NFCe.json.infNFe.avulsa.vDAR` | texto |
| `NFCe.json.infNFe.avulsa.xAgente` | texto |
| `NFCe.json.infNFe.avulsa.xOrgao` | texto |

### `cana`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.cana.deduc[].vDed` | texto |
| `NFCe.json.infNFe.cana.deduc[].xDed` | texto |
| `NFCe.json.infNFe.cana.forDia[].dia` | texto |
| `NFCe.json.infNFe.cana.forDia[].qtde` | texto |
| `NFCe.json.infNFe.cana.qTotAnt` | texto |
| `NFCe.json.infNFe.cana.qTotGer` | texto |
| `NFCe.json.infNFe.cana.qTotMes` | texto |
| `NFCe.json.infNFe.cana.ref` | texto |
| `NFCe.json.infNFe.cana.safra` | texto |
| `NFCe.json.infNFe.cana.vFor` | texto |
| `NFCe.json.infNFe.cana.vLiqFor` | texto |
| `NFCe.json.infNFe.cana.vTotDed` | texto |

### `cobr`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.cobr.dup[].dVenc` | texto |
| `NFCe.json.infNFe.cobr.dup[].nDup` | texto |
| `NFCe.json.infNFe.cobr.dup[].vDup` | texto |
| `NFCe.json.infNFe.cobr.fat.nFat` | texto |
| `NFCe.json.infNFe.cobr.fat.vDesc` | texto |
| `NFCe.json.infNFe.cobr.fat.vLiq` | texto |
| `NFCe.json.infNFe.cobr.fat.vOrig` | texto |

### `compra`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.compra.xCont` | texto |
| `NFCe.json.infNFe.compra.xNEmp` | texto |
| `NFCe.json.infNFe.compra.xPed` | texto |

### `dest`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.dest.CNPJ` | texto |
| `NFCe.json.infNFe.dest.CPF` | texto |
| `NFCe.json.infNFe.dest.IE` | texto |
| `NFCe.json.infNFe.dest.IM` | texto |
| `NFCe.json.infNFe.dest.ISUF` | texto |
| `NFCe.json.infNFe.dest.email` | texto |
| `NFCe.json.infNFe.dest.enderDest.CEP` | texto |
| `NFCe.json.infNFe.dest.enderDest.UF` | texto |
| `NFCe.json.infNFe.dest.enderDest.cMun` | texto |
| `NFCe.json.infNFe.dest.enderDest.cPais` | texto |
| `NFCe.json.infNFe.dest.enderDest.fone` | texto |
| `NFCe.json.infNFe.dest.enderDest.nro` | texto |
| `NFCe.json.infNFe.dest.enderDest.xBairro` | texto |
| `NFCe.json.infNFe.dest.enderDest.xCpl` | texto |
| `NFCe.json.infNFe.dest.enderDest.xLgr` | texto |
| `NFCe.json.infNFe.dest.enderDest.xMun` | texto |
| `NFCe.json.infNFe.dest.enderDest.xPais` | texto |
| `NFCe.json.infNFe.dest.idEstrangeiro` | texto |
| `NFCe.json.infNFe.dest.indIEDest` | número |
| `NFCe.json.infNFe.dest.xNome` | texto |

### `det[].imposto.COFINS`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.det[].imposto.COFINS.COFINSAliq.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.COFINS.COFINSAliq.pCOFINS` | texto |
| `NFCe.json.infNFe.det[].imposto.COFINS.COFINSAliq.vBC` | texto |
| `NFCe.json.infNFe.det[].imposto.COFINS.COFINSAliq.vCOFINS` | texto |
| `NFCe.json.infNFe.det[].imposto.COFINS.COFINSNT.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.COFINS.COFINSOutr.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.COFINS.COFINSOutr.pCOFINS` | texto |
| `NFCe.json.infNFe.det[].imposto.COFINS.COFINSOutr.qBCProd` | texto |
| `NFCe.json.infNFe.det[].imposto.COFINS.COFINSOutr.vAliqProd` | texto |
| `NFCe.json.infNFe.det[].imposto.COFINS.COFINSOutr.vBC` | texto |
| `NFCe.json.infNFe.det[].imposto.COFINS.COFINSOutr.vCOFINS` | texto |
| `NFCe.json.infNFe.det[].imposto.COFINS.COFINSQtde.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.COFINS.COFINSQtde.qBCProd` | texto |
| `NFCe.json.infNFe.det[].imposto.COFINS.COFINSQtde.vAliqProd` | texto |
| `NFCe.json.infNFe.det[].imposto.COFINS.COFINSQtde.vCOFINS` | texto |

### `det[].imposto.COFINSST`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.det[].imposto.COFINSST.pCOFINS` | texto |
| `NFCe.json.infNFe.det[].imposto.COFINSST.qBCProd` | texto |
| `NFCe.json.infNFe.det[].imposto.COFINSST.vAliqProd` | texto |
| `NFCe.json.infNFe.det[].imposto.COFINSST.vBC` | texto |
| `NFCe.json.infNFe.det[].imposto.COFINSST.vCOFINS` | texto |

### `det[].imposto.ICMS`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS00.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS00.modBC` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS00.orig` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS00.pFCP` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS00.pICMS` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS00.vBC` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS00.vFCP` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS00.vICMS` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS02.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS02.adRemICMS` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS02.orig` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS02.qBCMono` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS02.vICMSMono` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS10.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS10.modBC` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS10.modBCST` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS10.orig` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS10.pFCP` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS10.pFCPST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS10.pICMS` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS10.pICMSST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS10.pMVAST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS10.pRedBCST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS10.vBC` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS10.vBCFCP` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS10.vBCFCPST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS10.vBCST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS10.vFCP` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS10.vFCPST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS10.vICMS` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS10.vICMSST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS15.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS15.adRemICMS` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS15.adRemICMSReten` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS15.motRedAdRem` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS15.orig` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS15.pRedAdRem` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS15.qBCMono` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS15.qBCMonoReten` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS15.vICMSMono` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS15.vICMSMonoReten` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS20.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS20.indDeduzDeson` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS20.modBC` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS20.motDesICMS` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS20.orig` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS20.pFCP` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS20.pICMS` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS20.pRedBC` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS20.vBC` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS20.vBCFCP` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS20.vFCP` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS20.vICMS` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS20.vICMSDeson` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS30.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS30.indDeduzDeson` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS30.modBCST` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS30.motDesICMS` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS30.orig` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS30.pFCPST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS30.pICMSST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS30.pMVAST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS30.pRedBCST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS30.vBCFCPST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS30.vBCST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS30.vFCPST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS30.vICMSDeson` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS30.vICMSST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS40.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS40.indDeduzDeson` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS40.motDesICMS` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS40.orig` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS40.vICMSDeson` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS51.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS51.modBC` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS51.orig` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS51.pDif` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS51.pFCP` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS51.pICMS` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS51.pRedBC` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS51.vBC` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS51.vBCFCP` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS51.vFCP` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS51.vICMS` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS51.vICMSDif` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS51.vICMSOp` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS53.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS53.adRemICMS` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS53.orig` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS53.pDif` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS53.qBCMono` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS53.vICMSMono` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS53.vICMSMonoDif` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS53.vICMSMonoOp` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS60.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS60.orig` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS60.pFCPSTRet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS60.pICMSEfet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS60.pRedBCEfet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS60.pST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS60.vBCEfet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS60.vBCFCPSTRet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS60.vBCSTRet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS60.vFCPSTRet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS60.vICMSEfet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS60.vICMSSTRet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS60.vICMSSubstituto` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS61.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS61.adRemICMSRet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS61.orig` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS61.qBCMonoRet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS61.vICMSMonoRet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS70.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS70.indDeduzDeson` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS70.modBC` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS70.modBCST` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS70.motDesICMS` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS70.orig` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS70.pFCP` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS70.pFCPST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS70.pICMS` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS70.pICMSST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS70.pMVAST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS70.pRedBC` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS70.pRedBCST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS70.vBC` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS70.vBCFCP` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS70.vBCFCPST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS70.vBCST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS70.vFCP` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS70.vFCPST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS70.vICMS` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS70.vICMSDeson` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS70.vICMSST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS90.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS90.indDeduzDeson` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS90.modBC` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS90.modBCST` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS90.motDesICMS` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS90.orig` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS90.pFCP` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS90.pFCPST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS90.pICMS` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS90.pICMSST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS90.pMVAST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS90.pRedBC` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS90.pRedBCST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS90.vBC` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS90.vBCFCP` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS90.vBCFCPST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS90.vBCST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS90.vFCP` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS90.vFCPST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS90.vICMS` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS90.vICMSDeson` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMS90.vICMSST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSPart.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSPart.UFST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSPart.modBC` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSPart.modBCST` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSPart.orig` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSPart.pBCOp` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSPart.pFCPST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSPart.pICMS` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSPart.pICMSST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSPart.pMVAST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSPart.pRedBC` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSPart.pRedBCST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSPart.vBC` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSPart.vBCFCPST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSPart.vBCST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSPart.vFCPST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSPart.vICMS` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSPart.vICMSST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN101.CSOSN` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN101.orig` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN101.pCredSN` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN101.vCredICMSSN` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN102.CSOSN` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN102.orig` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN201.CSOSN` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN201.modBCST` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN201.orig` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN201.pCredSN` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN201.pFCPST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN201.pICMSST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN201.pMVAST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN201.pRedBCST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN201.vBCFCPST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN201.vBCST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN201.vCredICMSSN` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN201.vFCPST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN201.vICMSST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN202.CSOSN` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN202.modBCST` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN202.orig` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN202.pFCPST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN202.pICMSST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN202.pMVAST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN202.pRedBCST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN202.vBCFCPST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN202.vBCST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN202.vFCPST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN202.vICMSST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN500.CSOSN` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN500.orig` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN500.pFCPSTRet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN500.pICMSEfet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN500.pRedBCEfet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN500.pST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN500.vBCEfet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN500.vBCFCPSTRet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN500.vBCSTRet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN500.vFCPSTRet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN500.vICMSEfet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN500.vICMSSTRet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN500.vICMSSubstituto` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN900.CSOSN` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN900.modBC` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN900.modBCST` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN900.orig` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN900.pCredSN` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN900.pFCPST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN900.pICMS` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN900.pICMSST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN900.pMVAST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN900.pRedBC` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN900.pRedBCST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN900.vBC` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN900.vBCFCPST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN900.vBCST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN900.vCredICMSSN` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN900.vFCPST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN900.vICMS` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSSN900.vICMSST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSST.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSST.orig` | número |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSST.pFCPSTRet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSST.pICMSEfet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSST.pRedBCEfet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSST.pST` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSST.vBCEfet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSST.vBCFCPSTRet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSST.vBCSTDest` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSST.vBCSTRet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSST.vFCPSTRet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSST.vICMSEfet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSST.vICMSSTDest` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSST.vICMSSTRet` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMS.ICMSST.vICMSSubstituto` | texto |

### `det[].imposto.ICMSUFDest`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.det[].imposto.ICMSUFDest.pFCPUFDest` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMSUFDest.pICMSInter` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMSUFDest.pICMSInterPart` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMSUFDest.pICMSUFDest` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMSUFDest.vBCFCPUFDest` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMSUFDest.vBCUFDest` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMSUFDest.vFCPUFDest` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMSUFDest.vICMSUFDest` | texto |
| `NFCe.json.infNFe.det[].imposto.ICMSUFDest.vICMSUFRemet` | texto |

### `det[].imposto.II`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.det[].imposto.II.vBC` | texto |
| `NFCe.json.infNFe.det[].imposto.II.vDespAdu` | texto |
| `NFCe.json.infNFe.det[].imposto.II.vII` | texto |
| `NFCe.json.infNFe.det[].imposto.II.vIOF` | texto |

### `det[].imposto.IPI`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.det[].imposto.IPI.CNPJProd` | texto |
| `NFCe.json.infNFe.det[].imposto.IPI.IPINT.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.IPI.IPITrib.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.IPI.IPITrib.pIPI` | texto |
| `NFCe.json.infNFe.det[].imposto.IPI.IPITrib.qUnid` | texto |
| `NFCe.json.infNFe.det[].imposto.IPI.IPITrib.vBC` | texto |
| `NFCe.json.infNFe.det[].imposto.IPI.IPITrib.vIPI` | texto |
| `NFCe.json.infNFe.det[].imposto.IPI.IPITrib.vUnid` | texto |
| `NFCe.json.infNFe.det[].imposto.IPI.cEnq` | texto |
| `NFCe.json.infNFe.det[].imposto.IPI.cSelo` | texto |
| `NFCe.json.infNFe.det[].imposto.IPI.qSelo` | texto |

### `det[].imposto.ISSQN`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.det[].imposto.ISSQN.cListServ` | texto |
| `NFCe.json.infNFe.det[].imposto.ISSQN.cMun` | texto |
| `NFCe.json.infNFe.det[].imposto.ISSQN.cMunFG` | texto |
| `NFCe.json.infNFe.det[].imposto.ISSQN.cPais` | texto |
| `NFCe.json.infNFe.det[].imposto.ISSQN.cServico` | texto |
| `NFCe.json.infNFe.det[].imposto.ISSQN.indISS` | número |
| `NFCe.json.infNFe.det[].imposto.ISSQN.indIncentivo` | número |
| `NFCe.json.infNFe.det[].imposto.ISSQN.nProcesso` | texto |
| `NFCe.json.infNFe.det[].imposto.ISSQN.vAliq` | texto |
| `NFCe.json.infNFe.det[].imposto.ISSQN.vBC` | texto |
| `NFCe.json.infNFe.det[].imposto.ISSQN.vDeducao` | texto |
| `NFCe.json.infNFe.det[].imposto.ISSQN.vDescCond` | texto |
| `NFCe.json.infNFe.det[].imposto.ISSQN.vDescIncond` | texto |
| `NFCe.json.infNFe.det[].imposto.ISSQN.vISSQN` | texto |
| `NFCe.json.infNFe.det[].imposto.ISSQN.vISSRet` | texto |
| `NFCe.json.infNFe.det[].imposto.ISSQN.vOutro` | texto |

### `det[].imposto.PIS`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.det[].imposto.PIS.PISAliq.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.PIS.PISAliq.pPIS` | texto |
| `NFCe.json.infNFe.det[].imposto.PIS.PISAliq.vBC` | texto |
| `NFCe.json.infNFe.det[].imposto.PIS.PISAliq.vPIS` | texto |
| `NFCe.json.infNFe.det[].imposto.PIS.PISNT.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.PIS.PISOutr.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.PIS.PISOutr.pPIS` | texto |
| `NFCe.json.infNFe.det[].imposto.PIS.PISOutr.qBCProd` | texto |
| `NFCe.json.infNFe.det[].imposto.PIS.PISOutr.vAliqProd` | texto |
| `NFCe.json.infNFe.det[].imposto.PIS.PISOutr.vBC` | texto |
| `NFCe.json.infNFe.det[].imposto.PIS.PISOutr.vPIS` | texto |
| `NFCe.json.infNFe.det[].imposto.PIS.PISQtde.CST` | texto |
| `NFCe.json.infNFe.det[].imposto.PIS.PISQtde.qBCProd` | texto |
| `NFCe.json.infNFe.det[].imposto.PIS.PISQtde.vAliqProd` | texto |
| `NFCe.json.infNFe.det[].imposto.PIS.PISQtde.vPIS` | texto |

### `det[].imposto.PISST`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.det[].imposto.PISST.pPIS` | texto |
| `NFCe.json.infNFe.det[].imposto.PISST.qBCProd` | texto |
| `NFCe.json.infNFe.det[].imposto.PISST.vAliqProd` | texto |
| `NFCe.json.infNFe.det[].imposto.PISST.vBC` | texto |
| `NFCe.json.infNFe.det[].imposto.PISST.vPIS` | texto |

### `det[].imposto.ub01_IS`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.det[].imposto.ub01_IS.ub02_CSTIS` | texto |
| `NFCe.json.infNFe.det[].imposto.ub01_IS.ub03_CClassTribIS` | texto |
| `NFCe.json.infNFe.det[].imposto.ub01_IS.ub05_VBCIS` | texto |
| `NFCe.json.infNFe.det[].imposto.ub01_IS.ub06_PIS` | texto |
| `NFCe.json.infNFe.det[].imposto.ub01_IS.ub07_PISEspec` | texto |
| `NFCe.json.infNFe.det[].imposto.ub01_IS.ub08_UTrib` | texto |
| `NFCe.json.infNFe.det[].imposto.ub01_IS.ub09_QTrib` | texto |
| `NFCe.json.infNFe.det[].imposto.ub01_IS.ub10_VIS` | texto |
| `NFCe.json.infNFe.det[].imposto.ub01_IS.xmlname.local` | texto |
| `NFCe.json.infNFe.det[].imposto.ub01_IS.xmlname.space` | texto |

### `det[].imposto.ub12_IBSCBS`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub106_GTransfCred.ub107_VIBS` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub106_GTransfCred.ub108_VCBS` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub109_GCredPresIBSZFM.ub110_TpCredPresIBSZFM` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub109_GCredPresIBSZFM.ub111_VCredPresIBSZFM` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub13_CST` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub14_CClassTrib` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub16_VBC` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub17_GIBSUF.ub18_PIBSUF` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub17_GIBSUF.ub21_GDif.pdif` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub17_GIBSUF.ub21_GDif.vdif` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub17_GIBSUF.ub24_GDevTrib.vdevTrib` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub17_GIBSUF.ub26_GRed.paliqEfet` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub17_GIBSUF.ub26_GRed.predAliq` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub17_GIBSUF.ub35_VIBSUF` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub36_GIBSMun.ub37_PIBSMun` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub36_GIBSMun.ub40_GDif.pdif` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub36_GIBSMun.ub40_GDif.vdif` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub36_GIBSMun.ub43_GDevTrib.vdevTrib` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub36_GIBSMun.ub45_GRed.paliqEfet` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub36_GIBSMun.ub45_GRed.predAliq` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub36_GIBSMun.ub54_VIBSMun` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub54a_VIBS` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub55_GCBS.ub56_PCBS` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub55_GCBS.ub59_GDif.pdif` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub55_GCBS.ub59_GDif.vdif` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub55_GCBS.ub62_GDevTrib.vdevTrib` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub55_GCBS.ub64_GRed.paliqEfet` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub55_GCBS.ub64_GRed.predAliq` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub55_GCBS.ub67_VCBS` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub68_GTribRegular.ub69_CSTReg` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub68_GTribRegular.ub70_CClassTribReg` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub68_GTribRegular.ub71_PAliqEfetRegIBSUF` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub68_GTribRegular.ub72_VTribRegIBSUF` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub68_GTribRegular.ub72a_PAliqEfetRegIBSMun` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub68_GTribRegular.ub72b_VTribRegIBSMun` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub68_GTribRegular.ub72c_PAliqEfetRegCBS` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub68_GTribRegular.ub72d_VTribRegCBS` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub73_GIBSCredPres.ub74_CCredPres` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub73_GIBSCredPres.ub75_PCredPres` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub73_GIBSCredPres.ub76_VCredPres` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub73_GIBSCredPres.ub77_VCredPresCondSus` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub78_GCBSCredPres.ub79_CCredPres` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub78_GCBSCredPres.ub80_PCredPres` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub78_GCBSCredPres.ub81_VCredPres` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub78_GCBSCredPres.ub82_VCredPresCondSus` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub82a_GTribCompraGov.ub82b_PAliqIBSUF` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub82a_GTribCompraGov.ub82c_VTribIBSUF` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub82a_GTribCompraGov.ub82d_PAliqIBSMun` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub82a_GTribCompraGov.ub82e_VTribIBSMun` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub82a_GTribCompraGov.ub82f_PAliqCBS` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub15_GIBSCBS.ub82a_GTribCompraGov.ub82g_VTribCBS` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub84_GIBSCBSMono.ub104_VTotIBSMonoItem` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub84_GIBSCBSMono.ub105_VTotCBSMonoItem` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub84_GIBSCBSMono.ub84a_GMonoPadrao.ub85_QBCMono` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub84_GIBSCBSMono.ub84a_GMonoPadrao.ub86_AdRemIBS` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub84_GIBSCBSMono.ub84a_GMonoPadrao.ub87_AdRemCBS` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub84_GIBSCBSMono.ub84a_GMonoPadrao.ub88_VIBSMono` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub84_GIBSCBSMono.ub84a_GMonoPadrao.ub89_VCBSMono` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub84_GIBSCBSMono.ub90_GMonoReten.ub91_QBCMonoReten` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub84_GIBSCBSMono.ub90_GMonoReten.ub92_AdRemIBSReten` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub84_GIBSCBSMono.ub90_GMonoReten.ub93_VIBSMonoReten` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub84_GIBSCBSMono.ub90_GMonoReten.ub93a_AdRemCBSReten` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub84_GIBSCBSMono.ub90_GMonoReten.ub93b_VCBSMonoReten` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub84_GIBSCBSMono.ub94_GMonoRet.ub95_QBCMonoRet` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub84_GIBSCBSMono.ub94_GMonoRet.ub96_AdRemIBSRet` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub84_GIBSCBSMono.ub94_GMonoRet.ub97_VIBSMonoRet` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub84_GIBSCBSMono.ub94_GMonoRet.ub98_AdRemCBSRet` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub84_GIBSCBSMono.ub94_GMonoRet.ub98a_VCBSMonoRet` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub84_GIBSCBSMono.ub99_GMonoDif.ub100_PDifIBS` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub84_GIBSCBSMono.ub99_GMonoDif.ub101_VIBSMonoDif` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub84_GIBSCBSMono.ub99_GMonoDif.ub102_PDifCBS` | texto |
| `NFCe.json.infNFe.det[].imposto.ub12_IBSCBS.ub84_GIBSCBSMono.ub99_GMonoDif.ub103_VCBSMonoDif` | texto |

### `det[].imposto.vTotTrib`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.det[].imposto.vTotTrib` | texto |

### `det[].impostoDevol`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.det[].impostoDevol.IPI.vIPIDevol` | texto |
| `NFCe.json.infNFe.det[].impostoDevol.pDevol` | texto |

### `det[].infAdProd`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.det[].infAdProd` | texto |

### `det[].nItem`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.det[].nItem` | número |

### `det[].obsItem`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.det[].obsItem.obsCont.xCampo` | texto |
| `NFCe.json.infNFe.det[].obsItem.obsCont.xTexto` | texto |
| `NFCe.json.infNFe.det[].obsItem.obsFisco.xCampo` | texto |
| `NFCe.json.infNFe.det[].obsItem.obsFisco.xTexto` | texto |

### `det[].prod`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.det[].prod.CEST` | texto |
| `NFCe.json.infNFe.det[].prod.CFOP` | texto |
| `NFCe.json.infNFe.det[].prod.CNPJFab` | texto |
| `NFCe.json.infNFe.det[].prod.DI[].CNPJ` | texto |
| `NFCe.json.infNFe.det[].prod.DI[].CPF` | texto |
| `NFCe.json.infNFe.det[].prod.DI[].UFDesemb` | texto |
| `NFCe.json.infNFe.det[].prod.DI[].UFTerceiro` | texto |
| `NFCe.json.infNFe.det[].prod.DI[].adi[].cFabricante` | texto |
| `NFCe.json.infNFe.det[].prod.DI[].adi[].nAdicao` | texto |
| `NFCe.json.infNFe.det[].prod.DI[].adi[].nDraw` | texto |
| `NFCe.json.infNFe.det[].prod.DI[].adi[].nSeqAdic` | texto |
| `NFCe.json.infNFe.det[].prod.DI[].adi[].vDescDI` | texto |
| `NFCe.json.infNFe.det[].prod.DI[].cExportador` | texto |
| `NFCe.json.infNFe.det[].prod.DI[].dDI` | texto |
| `NFCe.json.infNFe.det[].prod.DI[].dDesemb` | texto |
| `NFCe.json.infNFe.det[].prod.DI[].nDI` | texto |
| `NFCe.json.infNFe.det[].prod.DI[].tpIntermedio` | número |
| `NFCe.json.infNFe.det[].prod.DI[].tpViaTransp` | número |
| `NFCe.json.infNFe.det[].prod.DI[].vAFRMM` | texto |
| `NFCe.json.infNFe.det[].prod.DI[].xLocDesemb` | texto |
| `NFCe.json.infNFe.det[].prod.EXTIPI` | texto |
| `NFCe.json.infNFe.det[].prod.NCM` | texto |
| `NFCe.json.infNFe.det[].prod.NVE[]` | texto |
| `NFCe.json.infNFe.det[].prod.arma[].descr` | texto |
| `NFCe.json.infNFe.det[].prod.arma[].nCano` | texto |
| `NFCe.json.infNFe.det[].prod.arma[].nSerie` | texto |
| `NFCe.json.infNFe.det[].prod.arma[].tpArma` | número |
| `NFCe.json.infNFe.det[].prod.cBenef` | texto |
| `NFCe.json.infNFe.det[].prod.cEAN` | texto |
| `NFCe.json.infNFe.det[].prod.cEANTrib` | texto |
| `NFCe.json.infNFe.det[].prod.cProd` | texto |
| `NFCe.json.infNFe.det[].prod.comb.CIDE.qBCProd` | texto |
| `NFCe.json.infNFe.det[].prod.comb.CIDE.vAliqProd` | texto |
| `NFCe.json.infNFe.det[].prod.comb.CIDE.vCIDE` | texto |
| `NFCe.json.infNFe.det[].prod.comb.CODIF` | texto |
| `NFCe.json.infNFe.det[].prod.comb.UFCons` | texto |
| `NFCe.json.infNFe.det[].prod.comb.cProdANP` | texto |
| `NFCe.json.infNFe.det[].prod.comb.descANP` | texto |
| `NFCe.json.infNFe.det[].prod.comb.encerrante.nBico` | texto |
| `NFCe.json.infNFe.det[].prod.comb.encerrante.nBomba` | texto |
| `NFCe.json.infNFe.det[].prod.comb.encerrante.nTanque` | texto |
| `NFCe.json.infNFe.det[].prod.comb.encerrante.vEncFin` | texto |
| `NFCe.json.infNFe.det[].prod.comb.encerrante.vEncIni` | texto |
| `NFCe.json.infNFe.det[].prod.comb.origComb[].cUFOrig` | texto |
| `NFCe.json.infNFe.det[].prod.comb.origComb[].indImport` | número |
| `NFCe.json.infNFe.det[].prod.comb.origComb[].pOrig` | texto |
| `NFCe.json.infNFe.det[].prod.comb.pBio` | texto |
| `NFCe.json.infNFe.det[].prod.comb.pGLP` | texto |
| `NFCe.json.infNFe.det[].prod.comb.pGNi` | texto |
| `NFCe.json.infNFe.det[].prod.comb.pGNn` | texto |
| `NFCe.json.infNFe.det[].prod.comb.qTemp` | texto |
| `NFCe.json.infNFe.det[].prod.comb.vPart` | texto |
| `NFCe.json.infNFe.det[].prod.detExport[].nDraw` | texto |
| `NFCe.json.infNFe.det[].prod.indEscala` | texto |
| `NFCe.json.infNFe.det[].prod.indTot` | número |
| `NFCe.json.infNFe.det[].prod.med.cProdANVISA` | texto |
| `NFCe.json.infNFe.det[].prod.med.vPMC` | texto |
| `NFCe.json.infNFe.det[].prod.med.xMotivoIsencao` | texto |
| `NFCe.json.infNFe.det[].prod.nFCI` | texto |
| `NFCe.json.infNFe.det[].prod.nItemPed` | texto |
| `NFCe.json.infNFe.det[].prod.nRECOPI` | texto |
| `NFCe.json.infNFe.det[].prod.qCom` | texto |
| `NFCe.json.infNFe.det[].prod.qTrib` | texto |
| `NFCe.json.infNFe.det[].prod.rastro[].cAgreg` | texto |
| `NFCe.json.infNFe.det[].prod.rastro[].dFab` | texto |
| `NFCe.json.infNFe.det[].prod.rastro[].dVal` | texto |
| `NFCe.json.infNFe.det[].prod.rastro[].nLote` | texto |
| `NFCe.json.infNFe.det[].prod.rastro[].qLote` | texto |
| `NFCe.json.infNFe.det[].prod.uCom` | texto |
| `NFCe.json.infNFe.det[].prod.uTrib` | texto |
| `NFCe.json.infNFe.det[].prod.vDesc` | texto |
| `NFCe.json.infNFe.det[].prod.vFrete` | texto |
| `NFCe.json.infNFe.det[].prod.vOutro` | texto |
| `NFCe.json.infNFe.det[].prod.vProd` | texto |
| `NFCe.json.infNFe.det[].prod.vSeg` | texto |
| `NFCe.json.infNFe.det[].prod.vUnCom` | texto |
| `NFCe.json.infNFe.det[].prod.vUnTrib` | texto |
| `NFCe.json.infNFe.det[].prod.veicProd.CMT` | texto |
| `NFCe.json.infNFe.det[].prod.veicProd.VIN` | texto |
| `NFCe.json.infNFe.det[].prod.veicProd.anoFab` | texto |
| `NFCe.json.infNFe.det[].prod.veicProd.anoMod` | texto |
| `NFCe.json.infNFe.det[].prod.veicProd.cCor` | texto |
| `NFCe.json.infNFe.det[].prod.veicProd.cCorDENATRAN` | texto |
| `NFCe.json.infNFe.det[].prod.veicProd.cMod` | texto |
| `NFCe.json.infNFe.det[].prod.veicProd.chassi` | texto |
| `NFCe.json.infNFe.det[].prod.veicProd.cilin` | texto |
| `NFCe.json.infNFe.det[].prod.veicProd.condVeic` | número |
| `NFCe.json.infNFe.det[].prod.veicProd.dist` | texto |
| `NFCe.json.infNFe.det[].prod.veicProd.espVeic` | número |
| `NFCe.json.infNFe.det[].prod.veicProd.lota` | texto |
| `NFCe.json.infNFe.det[].prod.veicProd.nMotor` | texto |
| `NFCe.json.infNFe.det[].prod.veicProd.nSerie` | texto |
| `NFCe.json.infNFe.det[].prod.veicProd.pesoB` | texto |
| `NFCe.json.infNFe.det[].prod.veicProd.pesoL` | texto |
| `NFCe.json.infNFe.det[].prod.veicProd.pot` | texto |
| `NFCe.json.infNFe.det[].prod.veicProd.tpComb` | texto |
| `NFCe.json.infNFe.det[].prod.veicProd.tpOp` | número |
| `NFCe.json.infNFe.det[].prod.veicProd.tpPint` | texto |
| `NFCe.json.infNFe.det[].prod.veicProd.tpRest` | número |
| `NFCe.json.infNFe.det[].prod.veicProd.tpVeic` | texto |
| `NFCe.json.infNFe.det[].prod.veicProd.xCor` | texto |
| `NFCe.json.infNFe.det[].prod.xPed` | texto |
| `NFCe.json.infNFe.det[].prod.xProd` | texto |

### `emit`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.emit.CNAE` | texto |
| `NFCe.json.infNFe.emit.CNPJ` | texto |
| `NFCe.json.infNFe.emit.CPF` | texto |
| `NFCe.json.infNFe.emit.CRT` | número |
| `NFCe.json.infNFe.emit.IE` | texto |
| `NFCe.json.infNFe.emit.IEST` | texto |
| `NFCe.json.infNFe.emit.IM` | texto |
| `NFCe.json.infNFe.emit.enderEmit.CEP` | texto |
| `NFCe.json.infNFe.emit.enderEmit.UF` | texto |
| `NFCe.json.infNFe.emit.enderEmit.cMun` | texto |
| `NFCe.json.infNFe.emit.enderEmit.cPais` | texto |
| `NFCe.json.infNFe.emit.enderEmit.fone` | texto |
| `NFCe.json.infNFe.emit.enderEmit.nro` | texto |
| `NFCe.json.infNFe.emit.enderEmit.xBairro` | texto |
| `NFCe.json.infNFe.emit.enderEmit.xCpl` | texto |
| `NFCe.json.infNFe.emit.enderEmit.xLgr` | texto |
| `NFCe.json.infNFe.emit.enderEmit.xMun` | texto |
| `NFCe.json.infNFe.emit.enderEmit.xPais` | texto |
| `NFCe.json.infNFe.emit.xFant` | texto |
| `NFCe.json.infNFe.emit.xNome` | texto |

### `entrega`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.entrega.CEP` | texto |
| `NFCe.json.infNFe.entrega.CNPJ` | texto |
| `NFCe.json.infNFe.entrega.CPF` | texto |
| `NFCe.json.infNFe.entrega.IE` | texto |
| `NFCe.json.infNFe.entrega.UF` | texto |
| `NFCe.json.infNFe.entrega.cMun` | texto |
| `NFCe.json.infNFe.entrega.cPais` | texto |
| `NFCe.json.infNFe.entrega.email` | texto |
| `NFCe.json.infNFe.entrega.fone` | texto |
| `NFCe.json.infNFe.entrega.nro` | texto |
| `NFCe.json.infNFe.entrega.xBairro` | texto |
| `NFCe.json.infNFe.entrega.xCpl` | texto |
| `NFCe.json.infNFe.entrega.xLgr` | texto |
| `NFCe.json.infNFe.entrega.xMun` | texto |
| `NFCe.json.infNFe.entrega.xNome` | texto |
| `NFCe.json.infNFe.entrega.xPais` | texto |

### `exporta`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.exporta.UFSaidaPais` | texto |
| `NFCe.json.infNFe.exporta.xLocDespacho` | texto |
| `NFCe.json.infNFe.exporta.xLocExporta` | texto |

### `ide`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.ide.NFref[].refCTe` | texto |
| `NFCe.json.infNFe.ide.NFref[].refECF.mod` | texto |
| `NFCe.json.infNFe.ide.NFref[].refECF.nCOO` | texto |
| `NFCe.json.infNFe.ide.NFref[].refECF.nECF` | texto |
| `NFCe.json.infNFe.ide.NFref[].refNF.AAMM` | texto |
| `NFCe.json.infNFe.ide.NFref[].refNF.CNPJ` | texto |
| `NFCe.json.infNFe.ide.NFref[].refNF.cUF` | texto |
| `NFCe.json.infNFe.ide.NFref[].refNF.mod` | texto |
| `NFCe.json.infNFe.ide.NFref[].refNF.nNF` | texto |
| `NFCe.json.infNFe.ide.NFref[].refNF.serie` | texto |
| `NFCe.json.infNFe.ide.NFref[].refNFP.AAMM` | texto |
| `NFCe.json.infNFe.ide.NFref[].refNFP.CNPJ` | texto |
| `NFCe.json.infNFe.ide.NFref[].refNFP.CPF` | texto |
| `NFCe.json.infNFe.ide.NFref[].refNFP.IE` | texto |
| `NFCe.json.infNFe.ide.NFref[].refNFP.cUF` | texto |
| `NFCe.json.infNFe.ide.NFref[].refNFP.mod` | texto |
| `NFCe.json.infNFe.ide.NFref[].refNFP.nNF` | texto |
| `NFCe.json.infNFe.ide.NFref[].refNFP.serie` | texto |
| `NFCe.json.infNFe.ide.NFref[].refNFe` | texto |
| `NFCe.json.infNFe.ide.NFref[].refNFeSig` | texto |
| `NFCe.json.infNFe.ide.cDV` | número |
| `NFCe.json.infNFe.ide.cMunFG` | texto |
| `NFCe.json.infNFe.ide.cNF` | texto |
| `NFCe.json.infNFe.ide.cUF` | texto |
| `NFCe.json.infNFe.ide.dhCont` | texto |
| `NFCe.json.infNFe.ide.dhEmi` | texto |
| `NFCe.json.infNFe.ide.dhSaiEnt` | texto |
| `NFCe.json.infNFe.ide.finNFe` | número |
| `NFCe.json.infNFe.ide.idDest` | número |
| `NFCe.json.infNFe.ide.indFinal` | número |
| `NFCe.json.infNFe.ide.indIntermed` | número |
| `NFCe.json.infNFe.ide.indPres` | número |
| `NFCe.json.infNFe.ide.mod` | número |
| `NFCe.json.infNFe.ide.nNF` | texto |
| `NFCe.json.infNFe.ide.natOp` | texto |
| `NFCe.json.infNFe.ide.procEmi` | número |
| `NFCe.json.infNFe.ide.serie` | texto |
| `NFCe.json.infNFe.ide.tpAmb` | número |
| `NFCe.json.infNFe.ide.tpEmis` | número |
| `NFCe.json.infNFe.ide.tpImp` | número |
| `NFCe.json.infNFe.ide.tpNF` | número |
| `NFCe.json.infNFe.ide.verProc` | texto |
| `NFCe.json.infNFe.ide.xJust` | texto |

### `infAdic`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.infAdic.infAdFisco` | texto |
| `NFCe.json.infNFe.infAdic.infCpl` | texto |
| `NFCe.json.infNFe.infAdic.obsCont[].xCampo` | texto |
| `NFCe.json.infNFe.infAdic.obsCont[].xTexto` | texto |
| `NFCe.json.infNFe.infAdic.obsFisco[].xCampo` | texto |
| `NFCe.json.infNFe.infAdic.obsFisco[].xTexto` | texto |
| `NFCe.json.infNFe.infAdic.procRef[].indProc` | número |
| `NFCe.json.infNFe.infAdic.procRef[].nProc` | texto |
| `NFCe.json.infNFe.infAdic.procRef[].tpAto` | texto |

### `infIntermed`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.infIntermed.CNPJ` | texto |
| `NFCe.json.infNFe.infIntermed.idCadIntTran` | texto |

### `infRespTec`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.infRespTec.CNPJ` | texto |
| `NFCe.json.infNFe.infRespTec.email` | texto |
| `NFCe.json.infNFe.infRespTec.fone` | texto |
| `NFCe.json.infNFe.infRespTec.hashCSRT` | texto |
| `NFCe.json.infNFe.infRespTec.idCSRT` | texto |
| `NFCe.json.infNFe.infRespTec.xContato` | texto |

### `pag`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.pag.CNPJPag` | texto |
| `NFCe.json.infNFe.pag.UFPag` | texto |
| `NFCe.json.infNFe.pag.detPag[].card.CNPJ` | texto |
| `NFCe.json.infNFe.pag.detPag[].card.CNPJReceb` | texto |
| `NFCe.json.infNFe.pag.detPag[].card.cAut` | texto |
| `NFCe.json.infNFe.pag.detPag[].card.idTermPag` | texto |
| `NFCe.json.infNFe.pag.detPag[].card.tBand` | texto |
| `NFCe.json.infNFe.pag.detPag[].card.tpIntegra` | número |
| `NFCe.json.infNFe.pag.detPag[].dPag` | texto |
| `NFCe.json.infNFe.pag.detPag[].indPag` | número |
| `NFCe.json.infNFe.pag.detPag[].tPag` | texto |
| `NFCe.json.infNFe.pag.detPag[].vPag` | texto |
| `NFCe.json.infNFe.pag.detPag[].xPag` | texto |
| `NFCe.json.infNFe.pag.vTroco` | texto |

### `retirada`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.retirada.CEP` | texto |
| `NFCe.json.infNFe.retirada.CNPJ` | texto |
| `NFCe.json.infNFe.retirada.CPF` | texto |
| `NFCe.json.infNFe.retirada.IE` | texto |
| `NFCe.json.infNFe.retirada.UF` | texto |
| `NFCe.json.infNFe.retirada.cMun` | texto |
| `NFCe.json.infNFe.retirada.cPais` | texto |
| `NFCe.json.infNFe.retirada.email` | texto |
| `NFCe.json.infNFe.retirada.fone` | texto |
| `NFCe.json.infNFe.retirada.nro` | texto |
| `NFCe.json.infNFe.retirada.xBairro` | texto |
| `NFCe.json.infNFe.retirada.xCpl` | texto |
| `NFCe.json.infNFe.retirada.xLgr` | texto |
| `NFCe.json.infNFe.retirada.xMun` | texto |
| `NFCe.json.infNFe.retirada.xNome` | texto |
| `NFCe.json.infNFe.retirada.xPais` | texto |

### `total`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.total.ICMSTot.qBCMono` | texto |
| `NFCe.json.infNFe.total.ICMSTot.qBCMonoRet` | texto |
| `NFCe.json.infNFe.total.ICMSTot.qBCMonoReten` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vBC` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vBCST` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vCOFINS` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vDesc` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vFCP` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vFCPST` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vFCPSTRet` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vFCPUFDest` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vFrete` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vICMS` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vICMSDeson` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vICMSMono` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vICMSMonoRet` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vICMSMonoReten` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vICMSUFDest` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vICMSUFRemet` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vII` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vIPI` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vIPIDevol` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vNF` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vOutro` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vPIS` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vProd` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vST` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vSeg` | texto |
| `NFCe.json.infNFe.total.ICMSTot.vTotTrib` | texto |
| `NFCe.json.infNFe.total.ISSQNtot.cRegTrib` | número |
| `NFCe.json.infNFe.total.ISSQNtot.dCompet` | texto |
| `NFCe.json.infNFe.total.ISSQNtot.vBC` | texto |
| `NFCe.json.infNFe.total.ISSQNtot.vCOFINS` | texto |
| `NFCe.json.infNFe.total.ISSQNtot.vDeducao` | texto |
| `NFCe.json.infNFe.total.ISSQNtot.vDescCond` | texto |
| `NFCe.json.infNFe.total.ISSQNtot.vDescIncond` | texto |
| `NFCe.json.infNFe.total.ISSQNtot.vISS` | texto |
| `NFCe.json.infNFe.total.ISSQNtot.vISSRet` | texto |
| `NFCe.json.infNFe.total.ISSQNtot.vOutro` | texto |
| `NFCe.json.infNFe.total.ISSQNtot.vPIS` | texto |
| `NFCe.json.infNFe.total.ISSQNtot.vServ` | texto |
| `NFCe.json.infNFe.total.retTrib.vBCIRRF` | texto |
| `NFCe.json.infNFe.total.retTrib.vBCRetPrev` | texto |
| `NFCe.json.infNFe.total.retTrib.vIRRF` | texto |
| `NFCe.json.infNFe.total.retTrib.vRetCOFINS` | texto |
| `NFCe.json.infNFe.total.retTrib.vRetCSLL` | texto |
| `NFCe.json.infNFe.total.retTrib.vRetPIS` | texto |
| `NFCe.json.infNFe.total.retTrib.vRetPrev` | texto |

### `transp`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.transp.balsa` | texto |
| `NFCe.json.infNFe.transp.modFrete` | número |
| `NFCe.json.infNFe.transp.reboque[].RNTC` | texto |
| `NFCe.json.infNFe.transp.reboque[].UF` | texto |
| `NFCe.json.infNFe.transp.reboque[].placa` | texto |
| `NFCe.json.infNFe.transp.retTransp.CFOP` | texto |
| `NFCe.json.infNFe.transp.retTransp.cMunFG` | texto |
| `NFCe.json.infNFe.transp.retTransp.pICMSRet` | texto |
| `NFCe.json.infNFe.transp.retTransp.vBCRet` | texto |
| `NFCe.json.infNFe.transp.retTransp.vICMSRet` | texto |
| `NFCe.json.infNFe.transp.retTransp.vServ` | texto |
| `NFCe.json.infNFe.transp.transporta.CNPJ` | texto |
| `NFCe.json.infNFe.transp.transporta.CPF` | texto |
| `NFCe.json.infNFe.transp.transporta.IE` | texto |
| `NFCe.json.infNFe.transp.transporta.UF` | texto |
| `NFCe.json.infNFe.transp.transporta.xEnder` | texto |
| `NFCe.json.infNFe.transp.transporta.xMun` | texto |
| `NFCe.json.infNFe.transp.transporta.xNome` | texto |
| `NFCe.json.infNFe.transp.vagao` | texto |
| `NFCe.json.infNFe.transp.veicTransp.RNTC` | texto |
| `NFCe.json.infNFe.transp.veicTransp.UF` | texto |
| `NFCe.json.infNFe.transp.veicTransp.placa` | texto |
| `NFCe.json.infNFe.transp.vol[].esp` | texto |
| `NFCe.json.infNFe.transp.vol[].lacres[].nLacre` | texto |
| `NFCe.json.infNFe.transp.vol[].marca` | texto |
| `NFCe.json.infNFe.transp.vol[].nVol` | texto |
| `NFCe.json.infNFe.transp.vol[].pesoB` | texto |
| `NFCe.json.infNFe.transp.vol[].pesoL` | texto |
| `NFCe.json.infNFe.transp.vol[].qVol` | texto |

### `versao`

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFe.versao` | texto |

### `NFCe`

Resolvido pelo adapter: `uuid` é a chave de idempotência e `xml` é o caminho do XML pronto.

| Caminho no JSON | Tipo |
| --- | --- |
| `NFCe.json.infNFeSupl.qrCode` | texto |
| `NFCe.json.infNFeSupl.urlChave` | texto |
| `NFCe.json.xmlns` | texto |
| `NFCe.uuid` | texto |
| `NFCe.xml` | texto |

### `paramsPDF`

Resolvido pelo adapter: controla a geração do DANFE na resposta (`gerarPDF`, `pdf_response`).

| Caminho no JSON | Tipo |
| --- | --- |
| `paramsPDF.csc` | texto |
| `paramsPDF.gerarPDF` | booleano |
| `paramsPDF.imprimir` | booleano |
| `paramsPDF.indexCSC` | número |
| `paramsPDF.indicePagina` | número |
| `paramsPDF.logoBase64` | texto |
| `paramsPDF.nomeImpressora` | texto |
| `paramsPDF.tamanhoPapel` | texto |