

```json
{
  "filename": "DECLINIO_COMPETENCIA_TRIBUNAL_JURI.json",
  "tags": [
    "declínio de competência",
    "tribunal do júri",
    "crime doloso contra a vida",
    "incompetência",
    "decisão"
  ],
  "descricao": "Modelo de decisão que declina da competência de um flagrante para a vara do júri (1ª Vara Criminal), por se tratar de crime doloso contra a vida. Versão para comunicação de prisão em flagrante; quando o declínio se der em inquérito ou em outra fase, usar DECLINIO_COMPETENCIA_TRIBUNAL_JURI_QUALQUER_FASE. Em qualquer hipótese, crime doloso contra a vida declina ao júri independentemente da fase do feito.",
  "titulo": "DECLÍNIO DE COMPETÊNCIA (CRIME DOLOSO CONTRA A VIDA)",
  "instrucao_llm": "Gerar decisão judicial com base nos blocos a seguir. Blocos 'fixo' devem ser reproduzidos literalmente. Blocos 'adaptavel' devem ser usados como base, e o conteúdo adaptado ao caso concreto. Blocos 'condicional' só devem ser incluídos se a condição descrita no 'identificador' ou 'descricao' for aplicável, e seu conteúdo deve ser adaptado.",
  "estrutura_decisao": [
    {
      "tipo": "adaptavel",
      "identificador": "relatorio_declinio_competencia",
      "conteudo_base": "Trata-se de comunicação da prisão em flagrante delito do autuado {NOME_AUTUADO} pela suposta prática do crime doloso contra a vida previsto no {ARTIGO_CRIME}."
    },
    {
      "tipo": "adaptavel",
      "identificador": "fundamentacao_e_dispositivo",
      "conteudo_base": "De acordo com o COJE deste Estado (art. 87, parágrafo único, da LC 100/07), compete à 1ª Vara Criminal processar e julgar crimes dolosos contra a vida.\n\nDesse modo, **declaro a incompetência deste juízo** e determino a remessa dos autos ao juízo da 1ª Vara Criminal desta comarca."
    },
    {
      "tipo": "adaptavel",
      "identificador": "fecho_assinatura",
      "conteudo_base": "Cumpra-se.\n\n{LOCALIDADE}/PE, data da assinatura eletrônica.\n\n**Lucas Tavares Coutinho**\n\nJuiz de Direito"
    }
  ]
}
```