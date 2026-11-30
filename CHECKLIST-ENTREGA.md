# Checklist de entrega acadêmica

- [ ] Frontend abre e permite criar conta/login.
- [ ] Dashboard carrega dados reais do Supabase.
- [ ] CRUD completo testado.
- [ ] RLS impede leitura/alteração cruzada entre usuários.
- [ ] Upload privado de recibo funciona.
- [ ] Gemini analisa recibo e usuário confirma antes de salvar.
- [ ] Repositório frontend no GitHub.
- [ ] Repositório backend no GitHub.
- [ ] Frontend publicado na Vercel.
- [ ] Backend publicado na Vercel.
- [ ] `GET /api/health` responde `{ "status": "ok" }`.
- [ ] CORS aceita apenas o domínio de produção e localhost.
- [ ] Variáveis secretas não estão no GitHub.
- [ ] URL do projeto Supabase anotada para a entrega.

## Demonstração de segurança
1. Crie duas contas de teste diferentes.
2. Cadastre uma despesa na conta A.
3. Entre na conta B e confirme que a despesa da conta A não aparece.
4. Tente buscar o ID da despesa A autenticado como B: deve retornar 404.
5. Confira no navegador que não existe GEMINI_API_KEY nem SUPABASE service_role no bundle do frontend.
6. Faça uma requisição sem Authorization: deve retornar 401.
