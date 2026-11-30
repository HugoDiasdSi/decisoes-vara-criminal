

```json
{
  "filename": "DECISAO_INDEFERIMENTO_PREVENTIVA_VIOLACAO_MONITORAMENTO_CRIME_PATRIMONIAL_SEM_VIOLENCIA.md",
  "tags": [
    "decisão",
    "indeferimento",
    "prisão preventiva",
    "monitoramento eletrônico",
    "descumprimento de cautelar",
    "violação por fim de bateria",
    "CEMER",
    "crime patrimonial sem violência",
    "proporcionalidade",
    "contraditório prévio",
    "art. 282, § 3º, do CPP",
    "art. 282, § 4º, do CPP",
    "TJPE"
  ],
  "descricao": "Modelo de decisão que indefere, por ora, pedido de prisão preventiva fundado em violações do monitoramento eletrônico (como fim de bateria noticiado pelo CEMER), em crime patrimonial sem violência ou grave ameaça, de pequeno valor e com bem restituído, quando a liberdade foi concedida na custódia a pedido do próprio MP e não há fato delitivo superveniente à soltura. Posicionamento do juízo: proporcionalidade e contraditório prévio da Defesa (art. 282, § 3º, do CPP) e informações técnicas completas sobre o equipamento antes de decretar a prisão.",
  "titulo": "INDEFERIMENTO DE PRISÃO PREVENTIVA POR VIOLAÇÃO DO MONITORAMENTO ELETRÔNICO EM CRIME PATRIMONIAL SEM VIOLÊNCIA",
  "instrucao_llm": "Gerar decisão judicial com base nos blocos a seguir. Blocos 'fixo' devem ser reproduzidos literalmente. Blocos 'adaptavel' devem ser usados como base, e o conteúdo adaptado ao caso concreto. Blocos 'condicional' só devem ser incluídos se a condição descrita for aplicável. A fundamentação sobre prisão segue também a skill fundamentar-prisao-cautelares.",
  "estrutura_decisao": [
    {
      "tipo": "adaptavel",
      "identificador": "relatorio",
      "conteudo_base": "Trata-se de requerimento de decretação da prisão preventiva de {NOME_ACUSADO}, formulado pelo Ministério Público (ID {ID_MANIFESTACAO}), em razão de violações do monitoramento eletrônico noticiadas pelo CEMER (Ofícios n. {NUMEROS_OFICIOS_CEMER}, IDs {IDS_OFICIOS_CEMER}).\n\nÉ o relatório. Decido."
    },
    {
      "tipo": "adaptavel",
      "identificador": "natureza_do_delito_e_custodia",
      "conteudo_base": "Com efeito, cuida-se de crime patrimonial sem emprego de violência ou grave ameaça à pessoa, cujo patrimônio subtraído foi estimado em cerca de R$ {VALOR_ESTIMADO} e integralmente recuperado e restituído ao ofendido na fase policial (ID {ID_DOCUMENTO}, fls. {FOLHAS}). Na audiência de custódia realizada em {DATA_CUSTODIA}, o próprio órgão ministerial postulou a liberdade provisória com cautelares, tendo sido homologado o flagrante e concedida a liberdade provisória sem fiança mediante obrigações diversas da prisão, entre elas o monitoramento eletrônico por {PRAZO_MONITORAMENTO} (ID {ID_DECISAO_CUSTODIA})."
    },
    {
      "tipo": "condicional",
      "identificador": "registros_anteriores_a_soltura",
      "descricao": "Usar quando a acusação invocar outros registros (BOEs, inquéritos) anteriores à soltura, sem condenação anterior nem fato delitivo posterior.",
      "conteudo_base": "Os registros mencionados pela acusação quanto a outros episódios patrimoniais na localidade (BOEs n. {NUMEROS_BOES}) remontam a {DATA_REGISTROS}, ou seja, em data anterior à própria audiência de custódia, não havendo, nos autos, certidão de condenação anterior ou demonstração de fato delitivo superveniente à soltura."
    },
    {
      "tipo": "adaptavel",
      "identificador": "violacoes_monitoramento_proporcionalidade",
      "conteudo_base": "No tocante às violações por {MOTIVO_DAS_VIOLACOES} noticiadas pelo CEMER (Ofícios n. {NUMEROS_OFICIOS_CEMER}, IDs {IDS_OFICIOS_CEMER}), embora mereçam registro e acompanhamento rigoroso, a decretação da custódia cautelar exige cautela e proporcionalidade, notadamente diante da natureza do delito apurado e da necessidade de assegurar o contraditório quanto às circunstâncias do funcionamento e carregamento do equipamento eletrônico (art. 282, § 3º, do CPP), não se mostrando demonstrado, de plano, que o caso reclame o sacrifício imediato da liberdade antes da oitiva da Defesa e da reunião de informações técnicas completas sobre o monitoramento."
    },
    {
      "tipo": "adaptavel",
      "identificador": "dispositivo",
      "descricao": "Comandos sugeridos a partir da fundamentação; ajustar ao que o juízo determinar.",
      "conteudo_base": "Ante o exposto, **indefiro, por ora, o pedido de decretação da prisão preventiva** de **{NOME_ACUSADO}**, mantidas as medidas cautelares impostas na audiência de custódia.\n\nIntime-se a Defesa para, no prazo de {PRAZO} dias, manifestar-se sobre as violações noticiadas pelo CEMER.\n\nOficie-se ao CEMER para que encaminhe, no mesmo prazo, relatório técnico completo sobre o funcionamento e o carregamento do equipamento no período.\n\nAdvirta-se o acusado de que o descumprimento das obrigações impostas poderá ensejar a substituição da medida, a imposição de outra em cumulação ou, em último caso, a decretação da prisão preventiva (art. 282, § 4º, e art. 312, § 1º, do CPP).\n\nCom as respostas, vista ao MP e, após, conclusos."
    },
    {
      "tipo": "adaptavel",
      "identificador": "fecho_assinatura",
      "conteudo_base": "{LOCALIDADE}/PE, data da assinatura eletrônica.\n\n**Lucas Tavares Coutinho**\n\nJuiz de Direito"
    }
  ],
  "exemplo_saida": "Com efeito, cuida-se de crime patrimonial sem emprego de violência ou grave ameaça à pessoa, cujo patrimônio subtraído foi estimado em cerca de R$ 800,00 e integralmente recuperado e restituído ao ofendido na fase policial (ID 257934574, fls. 8, 25 e 27). Na audiência de custódia realizada em 13/10/2026, o próprio órgão ministerial postulou a liberdade provisória com cautelares, tendo sido homologado o flagrante e concedida a liberdade provisória sem fiança mediante obrigações diversas da prisão, entre elas o monitoramento eletrônico por 90 (noventa) dias (ID 258013203). Os registros mencionados pela acusação quanto a outros episódios patrimoniais na localidade (BOEs n. 26E0127008954 e n. 26E0127008956) remontam a 10/10/2026, ou seja, em data anterior à própria audiência de custódia, não havendo, nos autos, certidão de condenação anterior ou demonstração de fato delitivo superveniente à soltura.\n\nNo tocante às violações por fim de bateria noticiadas pelo CEMER (Ofícios n. 22.10276/2026, ID 262661528, e n. 12.11647/2026, ID 264863644), embora mereçam registro e acompanhamento rigoroso, a decretação da custódia cautelar exige cautela e proporcionalidade, notadamente diante da natureza do delito apurado e da necessidade de assegurar o contraditório quanto às circunstâncias do funcionamento e carregamento do equipamento eletrônico (art. 282, § 3º, do CPP), não se mostrando demonstrado, de plano, que o caso reclame o sacrifício imediato da liberdade antes da oitiva da Defesa e da reunião de informações técnicas completas sobre o monitoramento.\n\nCamaragibe/PE, data da assinatura eletrônica.\n\n**Lucas Tavares Coutinho**\n\nJuiz de Direito"
}
```
