

```json
{
  "filename": "RECEBIMENTO_APELACAO_ART_600_CPP.md",
  "tags": [
    "recebimento de apelação",
    "art. 600 cpp",
    "razões em segunda instância",
    "carta de guia provisória",
    "decisão",
    "justiça gratuita",
    "custas recursais",
    "art. 99 cpc"
  ],
  "descricao": "Modelo de decisão para recebimento de recurso de apelação quando a defesa opta por apresentar as razões diretamente no Tribunal, conforme art. 600, § 4º, do CPP. Inclui bloco opcional que defere a gratuidade da justiça ao apelante (art. 99, § 3º, do CPC) e dispensa o preparo recursal.",
  "titulo": "RECEBIMENTO DE RECURSO DE APELAÇÃO (ART. 600, § 4º, CPP)",
  "instrucao_llm": "Gerar decisão judicial com base nos blocos a seguir. Blocos 'fixo' devem ser reproduzidos literalmente. Blocos 'adaptavel' devem ser usados como base, e o conteúdo adaptado ao caso concreto. Blocos 'condicional' só devem ser incluídos se a condição descrita no 'identificador' ou 'descricao' for aplicável, e seu conteúdo deve ser adaptado.",
  "estrutura_decisao": [
    {
      "tipo": "condicional",
      "identificador": "gratuidade_justica_custas_recursais",
      "descricao": "Usar este bloco quando o apelante (querelante, em ação penal privada) tiver sido intimado a recolher as custas recursais e comprovar a hipossuficiência econômica. Defere a gratuidade, dispensa o preparo e antecede o recebimento do recurso.",
      "conteudo_base": "Trata-se de Recurso de Apelação (ID {ID_APELACAO}) interposto pelo {QUALIDADE_DO_APELANTE} {NOME_DO_APELANTE} em face da sentença {NATUREZA_DA_SENTENCA} proferida nos autos (ID {ID_SENTENCA}).\n\nPor meio do despacho ID {ID_DESPACHO_CUSTAS}, determinei a intimação do apelante para comprovar o recolhimento das custas recursais ou demonstrar a impossibilidade de fazê-lo.\n\nEm resposta, o {QUALIDADE_DO_APELANTE} apresentou requerimento (ID {ID_REQUERIMENTO}) acompanhado de {DOCUMENTO_COMPROBATORIO} (ID {ID_DOCUMENTO}), demonstrando {SITUACAO_ECONOMICA_DEMONSTRADA}.\n\nA documentação juntada aos autos comprova a hipossuficiência econômica do {QUALIDADE_DO_APELANTE}, sendo suficiente para a manutenção do benefício da justiça gratuita inicialmente requerido na exordial.\n\nO art. 99, § 3º, do Código de Processo Civil estabelece presunção de veracidade da alegação de insuficiência deduzida por pessoa natural. No caso, {ANALISE_DOS_RENDIMENTOS}, corroboram a situação de vulnerabilidade econômica, justificando a dispensa do preparo recursal.\n\nAssim, defiro o pedido de justiça gratuita e dispenso o {QUALIDADE_DO_APELANTE} do recolhimento das custas recursais."
    },
    {
      "tipo": "fixo",
      "conteudo": "**Recebo o recurso de apelação** tempestivamente apresentado."
    },
    {
      "tipo": "condicional",
      "identificador": "razoes_segunda_instancia_art_600_cpp",
      "descricao": "Usar este bloco quando a defesa optar por apresentar as razões da apelação diretamente no Tribunal, conforme art. 600, § 4º, do CPP.",
      "conteudo_base": "Em razão da prerrogativa prevista no art. 600, § 4º, do CPP e utilizada pelo douto defensor, deixo de abrir vista dos presentes autos à parte apelada."
    },
    {
      "tipo": "fixo",
      "conteudo": "Certifique-se se todas as intimações foram providenciadas. Caso negativo, providenciem-se os expedientes faltantes."
    },
    {
      "tipo": "condicional",
      "identificador": "expedicao_carta_guia_provisoria",
      "descricao": "Usar este bloco se o réu estiver preso e a carta de guia provisória ainda não tiver sido expedida.",
      "conteudo_base": "**Expeça-se a competente carta de guia provisória caso o réu {NOME_REU} se encontre preso e ainda não tenha sido providenciada nos autos.**"
    },
    {
      "tipo": "fixo",
      "conteudo": "Remetam-se os autos ao egrégio Tribunal de Justiça do Estado de Pernambuco, com as cautelas de praxe."
    },
    {
      "tipo": "condicional",
      "identificador": "instrucao_retorno_autos_art_600_cpp",
      "descricao": "Usar este bloco como complemento quando a defesa optar por apresentar as razões da apelação diretamente no Tribunal (art. 600, § 4º, do CPP).",
      "conteudo_base": "Após a oferta das razões recursais na segunda instância e retorno dos autos a este juízo, abra-se vista ao MP para oferecimento de contrarrazões recursais e, após, voltem os autos ao e. TJPE."
    },
    {
      "tipo": "adaptavel",
      "identificador": "fecho_assinatura",
      "conteudo_base": "Cumpra-se.\n\n{LOCALIDADE}/PE, data da assinatura eletrônica.\n\n**Lucas Tavares Coutinho**\n\nJuiz de Direito"
    }
  ]
}
```
