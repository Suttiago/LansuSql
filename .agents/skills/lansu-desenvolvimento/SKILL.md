---
name: lansu-desenvolvimento
description: "Implementar funcionalidades, correções e refatorações em LansuSql."
---

# LansuSql — desenvolvimento

Leia as instruções aplicáveis e confira tests/test_base.py na raiz do repositório. Preserve a API pública em src/lansuSql, tipos e assinaturas que os consumidores usam. Verifique filtros compostos, paginação e limites de sessão.

## Implementar

1. Reconstrua o caso pelo ticket ou pedido. Identifique quem executa a ação, o resultado observável e o comportamento que precisa continuar funcionando. Confira o estado Git e separe edições anteriores.
2. Localize um fluxo semelhante e siga a entrada até a saída. Confirme quais camadas realmente existem. Se mudar um contrato compartilhado, compare consumidor e produtor, defina compatibilidade e registre a ordem de entrega.
3. Para defeitos, demonstre a falha com um caso mínimo quando viável. Implemente a menor alteração completa e inclua a regressão no padrão do projeto. Para dados persistidos, explicite migração, preservação de dados e recuperação.
4. Execute as verificações pertinentes abaixo. Revise o diff, incluindo arquivos novos. Entregue critérios atendidos, caminhos, comandos e resultados. Indique ao revisor o risco mais importante e ao testador o caso que pode refutar a correção.

## Como verificar neste projeto

No venv execute python -m pytest tests/test_base.py -q. Cubra operador inválido e páginas consecutivas. SQLite em memória não comprova compatibilidade PostgreSQL.

Em revisão ou ticket, use estas verificações como referência para avaliar cobertura ou definir o aceite. Diferencie testes sugeridos dos executados.
