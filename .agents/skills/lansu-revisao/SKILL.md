---
name: lansu-revisao
description: "Revisar diffs e PRs em busca de regressões em LansuSql."
---

# LansuSql — revisao

Leia as instruções aplicáveis e confira tests/test_base.py na raiz do repositório. Preserve a API pública em src/lansuSql, tipos e assinaturas que os consumidores usam. Verifique filtros compostos, paginação e limites de sessão.

## Revisar sem editar

Defina a base pelo pedido ou pelo destino do PR. Compare desde o ancestral comum quando houver branch de destino. Para trabalho local, confira separadamente índice, alterações fora do índice e arquivos novos. Informe a base e o escopo efetivamente lido.

Trace cada regra alterada até os consumidores. Tente demonstrar quebra de contrato, perda de dados, inconsistência após erro ou regressão de autorização. Em UI percorra estados de falha e recuperação. Em documentação teste o procedimento descrito contra os artefatos reais.

Ordene achados por impacto. Para cada um informe gravidade, arquivo e linha, condição reproduzível, comportamento observado ou inferido, consequência e teste que detectaria a falha. Separe problemas preexistentes e perguntas de produto. Se não houver achados, declare o que ficou sem cobertura. Não classifique preferência estética como bloqueio.

## Como verificar neste projeto

No venv execute python -m pytest tests/test_base.py -q. Cubra operador inválido e páginas consecutivas. SQLite em memória não comprova compatibilidade PostgreSQL.

Em revisão ou ticket, use estas verificações como referência para avaliar cobertura ou definir o aceite. Diferencie testes sugeridos dos executados.
