

```json
{
  "filename": "arquivamento_IP_-_decisao_generica_-_modelo_padrao.md",
  "tags": [
    "arquivamento",
    "inquérito policial",
    "art. 28 CPP",
    "ADI 6.305",
    "ciência da promoção",
    "decisão"
  ],
  "descricao": "Modelo de decisão que toma ciência da promoção de arquivamento do inquérito policial pelo MP, nos termos do art. 28 do CPP com a redação da Lei n. 13.964/2019 (ADI 6.305), e determina o arquivamento dos autos.",
  "titulo": "DECISÃO - CIÊNCIA DA PROMOÇÃO DE ARQUIVAMENTO (ART. 28 CPP)",
  "instrucao_llm": "Gerar decisão judicial com base nos blocos a seguir. Blocos 'fixo' devem ser reproduzidos literalmente. Blocos 'adaptavel' devem ser usados como base, e o conteúdo adaptado ao caso concreto. Blocos 'condicional' só devem ser incluídos se a condição descrita no 'identificador' ou 'descricao' for aplicável, e seu conteúdo deve ser adaptado.",
  "estrutura_decisao": [
    {
      "tipo": "adaptavel",
      "identificador": "relatorio",
      "conteudo_base": "Trata-se de inquérito policial instaurado para apurar a suposta prática de delito atribuído ao investigado.\n\nConcluídas as diligências investigatórias, manifestou-se o Ministério Público pelo arquivamento do feito pelos motivos ali elencados (ID {ID_PROMOCAO_ARQUIVAMENTO}).\n\nÉ o relato do necessário. Decido."
    },
    {
      "tipo": "fixo",
      "conteudo": "A Lei n. 13.964/2019 conferiu nova redação ao art. 28 do Código de Processo Penal e reconfigurou substancialmente o instituto do arquivamento do inquérito policial. A partir da vigência da norma, cuja eficácia restou plenamente reconhecida pelo Supremo Tribunal Federal no julgamento da ADI 6.305, o arquivamento passou a ostentar natureza de ato administrativo privativo do Ministério Público, sujeito a controle interno pela instância revisora do próprio órgão acusatório, e não mais a homologação judicial.\n\nNesse cenário normativo, ao Poder Judiciário compete apenas tomar ciência da promoção ministerial, sem juízo de mérito, salvo nas hipóteses em que a lei expressamente reserva ao magistrado uma atuação fiscalizatória residual ou quando o arquivamento se funda em causa que projete efeitos de coisa julgada material, como a atipicidade da conduta ou a extinção da punibilidade.\n\nDiante do exposto, considerando o atual desenho normativo do art. 28 do Código de Processo Penal, tomo ciência da promoção de arquivamento formulada pelo Ministério Público.\n\nFriso que, nos termos do art. 28, cabeça, do Código de Processo Penal, incumbe ao próprio órgão ministerial a comunicação às partes interessadas."
    },
    {
      "tipo": "condicional",
      "identificador": "destruicao_droga",
      "descricao": "Usar este bloco se houver droga apreendida nos autos.",
      "conteudo_base": "Destrua-se a droga apreendida, caso pertinente."
    },
    {
      "tipo": "condicional",
      "identificador": "destinacao_bens_apreendidos",
      "descricao": "Usar este bloco se houver bens apreendidos (armas, munições e acessórios, veículos, aparelhos celulares, numerário, drogas, demais objetos) ou fiança sem destinação já dada e individualizada nos autos. Incluir só os parágrafos pertinentes. Cada item deve ser individualizado no corpo do ato com os dados constantes dos autos, sem fórmula genérica ('armas porventura apreendidas', 'bens apreendidos') e sem remissão a anexo ou planilha. Armas: espécie, marca, calibre, número de série, NIAF, número e ID do laudo e número do caso NIAF/CORE; sem laudo nos autos, requisitar ao Instituto de Criminalística em 48 horas e determinar a destruição após a juntada; proprietário com CRAF, restituição; demais regras na seção 'Destinação de Bens Apreendidos e Fiança' do SKILL.md (IN Conjunta TJPE n. 24/2020 e Ofício-Circular n. 09/2026-CGJ). Se o modelo já tiver bloco próprio sobre fiança, usar aquele para a fiança.",
      "conteudo_base": "Quanto ao armamento apreendido, juntado o laudo pericial ({NUMERO_E_ID_DO_LAUDO}) e não mais interessando à persecução penal, **determino o encaminhamento ao Comando do Exército, para destruição**, por intermédio do Núcleo de Identificação de Armas de Fogo do Comando de Operações e Recursos Especiais da Polícia Civil de Pernambuco (NIAF/CORE/PCPE), de {ESPECIE_MARCA_CALIBRE_NUMERO_DE_SERIE_NIAF_E_CASO_NIAF_CORE}, bem como de eventuais munições e acessórios correspondentes, nos termos do art. 25 da Lei n. 10.826/2003. Comunique-se imediatamente, por meio eletrônico, ao NIAF/CORE/PCPE e à Secretaria de Defesa Social (art. 5º, § 4º, da Instrução Normativa Conjunta TJPE n. 24/2020), com cópia deste ato, que servirá como ofício.\n\nQuanto ao veículo {MARCA_MODELO_COR_PLACA_CHASSI_E_RENAVAM} (ID {ID_DO_AUTO_DE_APREENSAO}), {DESTINACAO_DO_VEICULO}.\n\nQuanto aos demais bens apreendidos, {DESCRICAO_INDIVIDUALIZADA_DE_CADA_BEM_E_RESPECTIVA_DESTINACAO}.\n\nQuanto à fiança recolhida no valor de {VALOR} (ID {ID_DO_COMPROVANTE}), {DESTINACAO_DA_FIANCA}."
    },
    {
      "tipo": "fixo",
      "conteudo": "Determino o arquivamento dos autos, com as anotações e baixas de praxe no sistema, sem prejuízo da reabertura nas hipóteses legalmente admitidas."
    },
    {
      "tipo": "adaptavel",
      "identificador": "fecho_assinatura",
      "conteudo_base": "{LOCALIDADE}/PE, data da assinatura eletrônica.\n\n**Lucas Tavares Coutinho**\n\nJuiz de Direito"
    }
  ]
}
```
