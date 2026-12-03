

```json
{
  "filename": "DECISAO_INDEFERIMENTO_TRANSFERENCIA_PRESIDIO_RECAMBIAMENTO_PRESO_PROVISORIO.md",
  "tags": [
    "indeferimento",
    "recambiamento",
    "transferência de presídio",
    "preso provisório",
    "art. 86 LEP",
    "videoconferência",
    "decisão"
  ],
  "descricao": "Modelo de decisão que indefere pedido de recambiamento de preso provisório custodiado em outro Estado para unidade prisional de Pernambuco, por competir ao juízo do local do estabelecimento, por o art. 86 da LEP se referir ao condenado e por a instrução seguir por videoconferência.",
  "titulo": "DECISÃO - INDEFERIMENTO DE TRANSFERÊNCIA DE PRESÍDIO (RECAMBIAMENTO)",
  "instrucao_llm": "Gerar decisão judicial com base nos blocos a seguir. Blocos 'fixo' devem ser reproduzidos literalmente. Blocos 'adaptavel' devem ser usados como base, e o conteúdo adaptado ao caso concreto. Blocos 'condicional' só devem ser incluídos se a condição descrita no 'identificador' ou 'descricao' for aplicável, e seu conteúdo deve ser adaptado.",
  "estrutura_decisao": [
    {
      "tipo": "adaptavel",
      "identificador": "relatorio",
      "conteudo_base": "Cuida-se de pedido formulado pela {REQUERENTE} em favor do acusado {NOME_DO_ACUSADO}, atualmente custodiado no {ESTABELECIMENTO_PRISIONAL_E_UF}, no qual pleiteia seu recambiamento para unidade prisional do Estado de Pernambuco, {PREFERENCIA_E_MOTIVO_DO_PEDIDO} (ID {ID_DO_PEDIDO}).\n\nCom vista dos autos, o representante do MPPE atuante perante este Juízo {SINTESE_DA_MANIFESTACAO_DO_MP} (ID {ID_MANIFESTACAO_MP}).\n\nEm apertada síntese, relatei.\n\nDECIDO."
    },
    {
      "tipo": "fixo",
      "conteudo": "Entendo que o pleito não pode ser acolhido por este Juízo."
    },
    {
      "tipo": "adaptavel",
      "identificador": "competencia_juizo_local",
      "conteudo_base": "O Juízo do local do estabelecimento prisional é quem deve analisar a questão da transferência dos presos provisórios. Apenas em situação urgente, a exemplo de risco concreto à integridade física do acusado, é que caberia uma atuação por parte deste Juízo, o que não é o caso em tela, uma vez que o pedido se ampara unicamente {FUNDAMENTO_DO_PEDIDO}."
    },
    {
      "tipo": "fixo",
      "conteudo": "Ademais, frise-se que a previsão legal de transferência para estabelecimento penal de outra unidade da federação, contida no art. 86 da Lei n. 7.210/1984, se refere ao condenado, o que também não é o caso dos autos."
    },
    {
      "tipo": "condicional",
      "identificador": "videoconferencia",
      "descricao": "Usar quando a instrução estiver sendo realizada por videoconferência com o custodiado requisitado no outro Estado.",
      "conteudo_base": "Tampouco a participação do acusado nos atos processuais reclama sua presença neste Estado, porquanto a audiência de instrução e julgamento vem sendo realizada por videoconferência, com a requisição do custodiado ao sistema penitenciário do Estado de {UF_DA_CUSTODIA}, conforme deliberado no termo de ID {ID_TERMO_AUDIENCIA}."
    },
    {
      "tipo": "fixo",
      "conteudo": "Assim, por falta de amparo legal, INDEFIRO o pedido.\n\nIntime-se. Ciência ao Ministério Público."
    },
    {
      "tipo": "adaptavel",
      "identificador": "providencia_seguinte",
      "conteudo_base": "Aguarde-se a realização da audiência em continuação."
    },
    {
      "tipo": "adaptavel",
      "identificador": "fecho_assinatura",
      "conteudo_base": "{LOCALIDADE}/PE, data da assinatura eletrônica.\n\n**Lucas Tavares Coutinho**\n\nJuiz de Direito"
    }
  ]
}
```
