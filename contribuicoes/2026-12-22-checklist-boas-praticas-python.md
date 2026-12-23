# Checklist de boas práticas em Python

Um checklist curto para revisar pequenos projetos antes de compartilhar ou publicar.

## Organização
- [ ] Separar responsabilidades em funções pequenas e reutilizáveis.
- [ ] Usar nomes claros para variáveis, funções e módulos.
- [ ] Manter arquivos e diretórios organizados por responsabilidade.

## Qualidade
- [ ] Validar entradas antes de processá-las.
- [ ] Tratar erros esperados com exceções específicas.
- [ ] Remover código duplicado e imports não utilizados.
- [ ] Seguir a PEP 8 sempre que possível.

## Testes e manutenção
- [ ] Testar os casos principais e os casos-limite.
- [ ] Registrar no README como configurar e executar o projeto.
- [ ] Não versionar senhas, tokens ou arquivos com dados sensíveis.
- [ ] Criar commits pequenos, com mensagens que expliquem a mudança.

## Antes de publicar
- [ ] Executar os testes.
- [ ] Conferir o diff com `git diff`.
- [ ] Verificar se o `.gitignore` cobre ambientes virtuais e arquivos temporários.

---
Material de referência para consulta durante o desenvolvimento.
