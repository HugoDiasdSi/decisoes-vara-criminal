

```json
{
  "filename": "DESPACHO_QUEIXA_CRIME_AUDIENCIA_RECONCILIACAO_ART_520_CPP.md",
  "tags": [
    "despacho",
    "decisão",
    "queixa-crime",
    "crimes contra a honra",
    "calúnia",
    "difamação",
    "injúria",
    "audiência de reconciliação",
    "audiência preliminar",
    "art. 520 cpp",
    "gratuidade da justiça",
    "justiça gratuita",
    "TJPE"
  ],
  "descricao": "Modelo padrão do magistrado para queixa-crime por crimes contra a honra (calúnia, difamação e injúria) quando regulares a procuração com poderes especiais (art. 44 do CPP) e as custas ou o pedido de gratuidade da justiça: defere a gratuidade (bloco condicional) e designa audiência de tentativa de reconciliação nos termos do art. 520 do CPP, com campos abertos para data e horário (__/__/____, às __h__) e bloco do QR Code após a assinatura no .html.",
  "titulo": "DESPACHO - QUEIXA-CRIME - GRATUIDADE DA JUSTIÇA E AUDIÊNCIA DE RECONCILIAÇÃO (ART. 520 DO CPP)",
  "instrucao_llm": "Gerar ato judicial enxuto para queixa-crime por crimes contra a honra com base nos blocos a seguir. Blocos fixo devem ser reproduzidos literalmente. Blocos adaptavel devem ser usados como base, e o conteúdo adaptado ao caso concreto. Blocos condicional só devem ser incluídos se a condição for aplicável. Manter sempre os campos abertos para data e horário da audiência (__/__/____, às __h__) e colar o bloco canônico do QR Code após a assinatura no .html, sem menção à modalidade da audiência no texto.",
  "estrutura_decisao": [
    {
      "tipo": "condicional",
      "identificador": "gratuidade_justica",
      "descricao": "Incluir quando houver pedido de gratuidade da justiça formulado pelo(a) querelante.",
      "conteudo_base": "**Defiro o pedido de gratuidade da justiça** formulado pelo(a) querelante, tendo em vista a documentação apresentada."
    },
    {
      "tipo": "fixo",
      "identificador": "designacao_audiencia_reconciliacao_520",
      "conteudo": "**Designo o dia __/__/____, às __h__**, para realização de audiência de tentativa de reconciliação entre as partes, nos termos do art. 520 do Código de Processo Penal."
    },
    {
      "tipo": "fixo",
      "identificador": "expedientes_e_fecho",
      "conteudo": "Expedientes necessários.\n\nCumpra-se."
    },
    {
      "tipo": "adaptavel",
      "identificador": "fecho_assinatura",
      "conteudo_base": "{LOCALIDADE}/PE, data da assinatura eletrônica.\n\n**Lucas Tavares Coutinho**\n\nJuiz de Direito"
    }
  ],
  "exemplo_saida": "**DESPACHO**\n\n**Defiro o pedido de gratuidade da justiça** formulado pelo querelante, tendo em vista a documentação apresentada.\n\n**Designo o dia __/__/____, às __h__**, para realização de audiência de tentativa de reconciliação entre as partes, nos termos do art. 520 do Código de Processo Penal.\n\nExpedientes necessários.\n\nCumpra-se.\n\nCamaragibe/PE, data da assinatura eletrônica.\n\n**Lucas Tavares Coutinho**\n\nJuiz de Direito"
}
```
