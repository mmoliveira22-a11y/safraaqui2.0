# Safraaqui - Marketplace de Serviços Agrícolas

## Descrição do Projeto

Safraaqui é uma plataforma digital que conecta produtores rurais a prestadores de serviços agrícolas, como colheita, pulverização, plantio e outros serviços essenciais para o agronegócio brasileiro. O projeto foi desenvolvido como um MVP (Minimum Viable Product) para apresentação a investidores.

Este é um site estático, ou seja, não requer servidor backend para funcionar. Todos os dados são simulados localmente no navegador, tornando o deploy simples e rápido.

## Estrutura do Projeto

```
safraaqui/
├── index.html              # Página inicial (landing page)
├── dashboard-produtor.html # Dashboard do produtor rural
├── dashboard-prestador.html # Dashboard do prestador de serviços
├── css/
│   ├── styles.css         # Estilos principais do site
│   └── icons.css          # Ícones SVG locais (sem CDN)
├── js/
│   ├── auth.js            # Sistema de autenticação
│   ├── app.js             # Lógica da aplicação
│   └── map.js             # Funcionalidade do mapa
└── README.md              # Este arquivo
```

## Como Usar

### Para Visualizar Localmente

1. **Baixe os arquivos**: Extraia todos os arquivos em uma pasta no seu computador.

2. **Abra o arquivo index.html**: Dê duplo clique no arquivo `index.html` para abrir no seu navegador (Chrome, Firefox, Edge, Safari).

3. **Teste os logins**:
   
   **Como Produtor:**
   - Email: `produtor@teste.com`
   - Senha: `123456`
   
   **Como Prestador:**
   - Email: `prestador@teste.com`
   - Senha: `123456`
   
   Ou crie uma conta nova usando o formulário de cadastro.

### Para Fazer Deploy no Netlify

O Netlify é um serviço gratuito de hospedagem de sites estáticos. Siga os passos abaixo:

#### Opção 1: Upload Direto (Mais Fácil)

1. Acesse [app.netlify.com](https://app.netlify.com) e faça login ou crie uma conta.

2. Clique em **"Add new site"** e selecione **"Deploy manually"**.

3. Arraste e solte a pasta completa do projeto Safraaqui (contendo todos os arquivos e pastas) na área indicada.

4. Aguarde o upload e o Netlify gerará automaticamente um link para o seu site.

5. O site estará disponível em um link como: `https://safraaqui-algumacoisa.netlify.app`

#### Opção 2: Integração com GitHub

Se você preferir usar GitHub:

1. Crie um novo repositório no GitHub (ex: `safraaqui`).

2. Faça upload de todos os arquivos do projeto para o repositório.

3. Acesse [app.netlify.com](https://app.netlify.com) e clique em **"Add new site"** → **"Import an existing project"**.

4. Selecione **GitHub** e escolha o seu repositório.

5. O Netlify detectará automaticamente as configurações e fará o deploy.

6. A cada push no GitHub, o Netlify atualizará automaticamente o site.

## Funcionalidades

### Página Inicial
- Apresentação do Safraaqui e seus benefícios
- Seção de problemas enfrentados pelo agronegócio
- Features e funcionalidades da plataforma
- Como funciona (passo a passo)
- Chamada para ação (CTA)
- Rodapé com informações de contato

### Dashboard do Produtor
- Estatísticas de solicitações
- Mapa interativo com prestadores próximos
- Lista de solicitações criadas
- Filtros por status (Pendente, Aceito, Concluído)
- Busca por solicitações
- Formulário para criar nova solicitação

### Dashboard do Prestador
- Estatísticas de oportunidades
- Mapa com demandas na região
- Lista de oportunidades disponíveis
- Serviços em andamento
- Atualização de status de serviços

## Dados de Teste

O sistema utiliza dados mockados para demonstração:

### Solicitações do Produtor
- Colheita de Soja - Lucas do Rio Verde, MT
- Pulverização - Sorriso, MT
- Plantio de Milho - Nova Mutum, MT

### Oportunidades do Prestador
- Colheita de Soja - Lucas do Rio Verde, MT (15 km)
- Pulverização - Sorriso, MT (8 km)
- Aplicação de Calcário - Tangará da Serra, MT (45 km)
- Gradagem - Campo Novo do Parecis, MT (32 km)

## Características Técnicas

### Sem Dependências Externas
- Todos os ícones estão inclusos localmente (SVG inline no CSS)
- Não utiliza FontAwesome ou outras bibliotecas externas
- Funciona mesmo sem conexão com internet (após carregamento inicial)
- Carregamento rápido e confiável

### Design Responsivo
- Layout otimizado para dispositivos móveis
- Menu mobile adaptativo
- Grid flexível para diferentes tamanhos de tela

### Cores da Identidade Visual
- Verde Floresta: #2E7D32 (Primária)
- Verde Claro: #81C784 (Secundária)
- Âmbar: #FFC107 (Destaque/Ação)

## Solução de Problemas

### O site não carrega os ícones
- Verifique se todos os arquivos estão na mesma pasta
- Certifique-se de que o arquivo `css/icons.css` existe
- Atualize a página (Ctrl + F5 para forçar recarregamento)

### O mapa não aparece
- O mapa é uma representação visual mockada
- Os marcadores são adicionados via JavaScript
- Verifique se o JavaScript está habilitado no navegador

### Não consigo fazer login
- Use os dados de teste: `produtor@teste.com` / `123456` ou `prestador@teste.com` / `123456`
- Ou cadastre um novo usuário usando o formulário

## Próximos Passos (para desenvolvimento futuro)

Para transformar este MVP em um produto completo, considere:

1. **Backend**: Implementar API com Node.js/Python para persistência real de dados

2. **Banco de Dados**: PostgreSQL com PostGIS para geolocalização

3. **Mapas**: Integrar Mapbox ou Google Maps para mapas reais

4. **Autenticação**: Implementar JWT ou OAuth para autenticação segura

5. **Pagamentos**: Integração com gateway de pagamento ( escrow )

6. **Notificações**: Sistema de push notifications para novas oportunidades

7. **Avaliações**: Sistema de rating e reviews para prestadores

8. **App Mobile**: Versão native ou PWA para dispositivos móveis

## Licença

Este projeto é de uso livre para fins de demonstração e desenvolvimento.

---

Desenvolvido para o agronegócio brasileiro. 🌱
