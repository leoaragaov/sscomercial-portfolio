# SS Comercial — Loja virtual e painel de gestão

Plataforma completa de vendas on-line para uma loja de **materiais de construção em Maceió/AL**: loja virtual com finalização pelo WhatsApp, campanhas sazonais (como a Black Friday) e um painel administrativo que cuida de pedidos, entregas, financeiro, clientes, equipe e e-mails.

🔗 **Site em produção:** [sscomercial.com](https://sscomercial.com)

> **Sobre as imagens:** as telas são capturas reais do sistema em produção. Todos os dados de clientes, pedidos, equipe, e-mails e valores do painel são **fictícios**, criados só para esta vitrine (e-mails `@exemplo.com`, telefones `(82) 90000-xxxx`, documentos zerados). O código-fonte é privado.

---

## Loja virtual

| Página inicial | Catálogo |
|---|---|
| ![Página inicial](imagens/01-home.webp) | ![Catálogo de produtos](imagens/02-produtos.webp) |

| Ofertas da campanha | Página de produto |
|---|---|
| ![Ofertas](imagens/03-promocoes.webp) | ![Produto](imagens/04-produto.webp) |

| Carrinho | Checkout |
|---|---|
| ![Carrinho](imagens/05-carrinho.webp) | ![Checkout](imagens/09-checkout.webp) |

**No celular**

| Início | Catálogo | Produto |
|---|---|---|
| ![Início no celular](imagens/06-mobile-home.webp) | ![Catálogo no celular](imagens/07-mobile-produtos.webp) | ![Produto no celular](imagens/08-mobile-produto.webp) |

**O que a loja faz**

- Catálogo por departamentos, busca e produtos com variações (opções do mesmo item).
- **Campanhas sazonais** que mudam o visual do site inteiro e definem quais produtos entram, o desconto de cada um e as formas de pagamento aceitas.
- Carrinho com economia por item, cupons de desconto e desconto para PIX.
- Checkout com **entrega própria ou retirada na loja**, escolha de turno (manhã ou tarde) e endereços salvos.
- **Frete por bairro calculado no servidor**, com frete grátis acima de um valor mínimo.
- O pedido é gravado no sistema e enviado já resumido para os vendedores **pelo WhatsApp**.
- Layout responsivo, pensado para quem compra pelo celular.

---

## Painel administrativo

| Dashboard | Acessos e funil de vendas |
|---|---|
| ![Dashboard](imagens/10-painel-dashboard.webp) | ![Acessos](imagens/11-painel-acessos.webp) |

| Pedidos | Financeiro |
|---|---|
| ![Pedidos](imagens/12-painel-pedidos.webp) | ![Financeiro](imagens/13-painel-financeiro.webp) |

| Entregas | Produtos |
|---|---|
| ![Entregas](imagens/14-painel-entregas.webp) | ![Produtos](imagens/15-painel-produtos.webp) |

| Clientes | E-mails |
|---|---|
| ![Clientes](imagens/16-painel-clientes.webp) | ![E-mails](imagens/17-painel-emails.webp) |

| Equipe | Campanhas e temas |
|---|---|
| ![Equipe](imagens/18-painel-equipe.webp) | ![Campanhas](imagens/19-painel-campanha.webp) |

| Horários de funcionamento | Histórico de alterações |
|---|---|
| ![Horários](imagens/20-painel-horarios.webp) | ![Histórico](imagens/21-painel-historico.webp) |

| Frete por bairro |
|---|
| ![Frete](imagens/22-painel-frete.webp) |

**O que o painel faz**

- **Dashboard:** novos pedidos, vendas do dia, ticket médio e **aniversariantes com mensagem de parabéns pronta** para enviar pelo WhatsApp com um clique.
- **Acessos:** análise de visitas própria, sem ferramentas de terceiros: visitantes, páginas vistas, tempo médio, cidades, origem do tráfego e funil (visita → produto → carrinho → checkout → pedido).
- **Pedidos e entregas:** acompanhamento por status, entregas atribuídas a motoristas (cada um com acesso só às suas entregas) e indicadores de entregas e falhas.
- **Financeiro:** receitas e despesas, lucro, pedidos aguardando pagamento, visão por região, cliente e produto, demonstrativo de resultado e exportação em CSV.
- **Clientes:** cadastro completo, filtro por região e exportação em CSV, Excel e PDF.
- **E-mails:** caixa de entrada do e-mail da empresa dentro do painel, com avisos de novas mensagens.
- **Equipe:** vendedores e motoristas, com permissões separadas por função.
- **Configurações:** dados da empresa, regras de venda, frete, horários, categorias, cupons, temas de campanha e notificações.
- **Notificações push:** pedidos novos e e-mails chegam no celular mesmo com o app fechado.
- **Histórico de alterações:** registra quem mudou o quê e quando (campanha, preços, cupons, frete, equipe). É gravado pelo próprio banco e ninguém consegue apagar pelo site.

---

## Tecnologias

| Área | Ferramentas |
|---|---|
| Interface | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui |
| Dados e formulários | TanStack Query, React Hook Form |
| Gráficos e relatórios | Recharts, exportação para CSV, Excel e PDF |
| Banco e autenticação | Supabase (PostgreSQL, Auth, Row Level Security, funções RPC) |
| Servidor complementar | Endpoints PHP na hospedagem (temas, configurações, e-mail, push, analytics) |
| Notificações | Web Push (VAPID) |
| Qualidade | Vitest e Testing Library (mais de 460 testes) |

## Arquitetura

```
 Navegador (React + Vite)
   │
   ├── Supabase ── PostgreSQL com RLS
   │                 ├─ funções RPC para pedido, frete e relatórios
   │                 └─ gatilhos de auditoria
   │
   └── API PHP na hospedagem
         ├─ tema da campanha e configurações da loja
         ├─ caixa de e-mail da empresa
         ├─ notificações push
         └─ analytics próprio
```

- **O preço é decidido no servidor.** O pedido é criado por uma função no banco que recalcula preços, descontos da campanha, cupons e frete. O valor mostrado no navegador nunca é tomado como verdade.
- **Acesso por função.** Cliente, vendedor, motorista e administrador enxergam só o que lhes cabe, garantido por políticas no próprio banco (RLS), não só pela interface.
- **Edição segura da campanha.** Duas pessoas editando ao mesmo tempo não sobrescrevem o trabalho uma da outra: o servidor recusa a gravação feita sobre uma versão antiga e guarda cópia de cada versão anterior.

## Segurança

A segurança foi tratada desde o início e revisada com base no **OWASP Top 10**. As medidas abaixo estão em produção.

### Controle de acesso
- **Row Level Security (RLS) no PostgreSQL:** cada tabela tem políticas que definem quem pode ler ou alterar cada linha. Isso é garantido pelo banco, e não só escondendo botões na interface.
- **Quatro perfis com permissões separadas:** cliente, vendedor, motorista e administrador. O motorista só enxerga as entregas atribuídas a ele, e o cliente só vê os próprios pedidos e endereços.
- **Funções privilegiadas do banco protegidas:** todas conferem o perfil de quem chama e têm o caminho de busca (`search_path`) fixado, o que impede o sequestro de funções. As funções administrativas não podem ser executadas por visitantes não logados.
- **Endpoints de escrita do servidor PHP:** exigem um administrador autenticado (a sessão é conferida no Supabase) e só aceitam chamadas vindas do próprio site.

### Integridade dos pedidos e preços
- **O servidor decide o valor final do pedido.** Uma função no banco recalcula o preço de cada item, os descontos da campanha, os cupons, o desconto do PIX e o frete. Se alguém mexer no navegador ou na requisição, o preço cobrado não muda.
- **O frete é calculado no servidor** a partir do endereço salvo do próprio cliente. Não é possível usar o endereço de outra pessoa nem informar um valor de frete por conta própria.
- **Estoque com trava por linha:** as linhas são travadas durante o pedido (`SELECT … FOR UPDATE`), então duas compras simultâneas não vendem a mesma unidade.
- **Regras de consistência no banco:** restrições `CHECK` impedem valores inválidos, como preço ou quantidade negativos.

### Auditoria e rastreabilidade
- **Histórico de alterações gravado pelo próprio banco**, por gatilhos. Registra quem mudou, o quê, quando, e o valor antes e depois: campanha, preços, cupons, frete, configurações e permissões da equipe.
- **Ninguém consegue editar ou apagar esse histórico pelo site**, nem um administrador. As permissões de alteração foram revogadas no banco.
- **Campos sensíveis**, como chaves, tokens e senhas, aparecem como "(oculto)" no histórico.
- **Edição concorrente protegida:** se duas pessoas editam a campanha ao mesmo tempo, o servidor recusa a gravação feita sobre uma versão desatualizada, em vez de sobrescrever em silêncio. Antes de cada gravação, a versão anterior é guardada como cópia de segurança.

### Proteção contra injeção e conteúdo malicioso
- **Dados de entrada validados e limitados no servidor:** listas fixas de campos aceitos, limpeza de HTML e tamanho máximo para cada campo.
- **Consultas ao banco parametrizadas** (cliente Supabase e funções RPC), sem montar SQL a partir de texto digitado.
- **E-mails recebidos abertos com isolamento:** o HTML aparece numa moldura isolada (`iframe sandbox`), sem execução de scripts. Anexos são sempre baixados, nunca abertos direto no navegador.
- **E-mails enviados:** o texto é escapado e os destinatários são validados antes do envio.

### Segredos e configuração
- **Nenhuma chave privilegiada vai para o navegador.** Chaves de serviço, senhas de e-mail e chaves de notificação ficam numa pasta fora da área pública do servidor.
- **Rotinas automáticas** (como o envio de notificações) são protegidas por um segredo, comparado em tempo constante.
- **Nenhuma senha no código:** os scripts de publicação leem as credenciais de um arquivo local que não é versionado.

### Transporte e navegador
- **HTTPS obrigatório**, com redirecionamento automático e **HSTS**.
- **Cabeçalhos de segurança:**
  - `X-Frame-Options`, contra clickjacking;
  - `X-Content-Type-Options: nosniff`;
  - `Referrer-Policy`;
  - `Permissions-Policy`, que bloqueia câmera, microfone, USB e outros recursos que o site não usa.
- **CORS restrito:** só a leitura é aberta. A gravação só é aceita a partir do próprio domínio.
- **Publicação por FTPS (FTP criptografado)**, com verificação do certificado do servidor.

### Privacidade (LGPD)
- **Análise de acessos própria**, sem enviar dados de visitantes a ferramentas de terceiros.
- **O IP do visitante não é gravado.** Ele serve só para estimar a cidade, numa base de dados local, e para limitar abusos.
- **O contador de acessos** aceita apenas chamadas do próprio site, limita o número de eventos por visitante e descarta robôs.

### Qualidade e manutenção
- **Mais de 460 testes automatizados** (Vitest e Testing Library), incluindo testes das proteções de segurança. Eles rodam sem acesso à internet, para nunca tocar em dados reais.
- **Dependências revisadas** com `audit`, e as versões vulneráveis foram atualizadas.
- **Mudanças no banco versionadas** em mais de 100 migrações SQL.

---

Desenvolvido sob medida para a SS Comercial — Material de Construção, Maceió/AL.
