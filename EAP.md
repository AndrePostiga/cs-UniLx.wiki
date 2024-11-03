Nesta página contem todas as EAPS do projeto por tipo

# Contas
```mermaid
flowchart LR
    A[1.Contas]
    
    %% Autenticação
    A --> B1[1.1 Autenticação]
    B1 --> B1_1[1.1.1 Autenticação]
    B1 --> B1_2[1.1.2 Roles - Permissões e Acessos]
    B1 --> B1_3[1.1.3 Autenticação usando Supabase Auth]
    
    %% Gestão de Perfis
    A --> B2[1.2 Gestão de Perfis]
    
    %% Criação de usuário com envio de email
    B2 --> B2_1[1.2.1 Criação de usuário]
    B2_1 --> B2_1_1[1.2.1.1 Envio de Email de boas vindas]
    
    %% Update de foto de perfil com Geração de PresignUrl
    B2 --> B2_2[1.2.2 Update de foto de perfil]
    B2_2 --> B2_2_1[1.2.2.1 Geração de PresignUrl]
    
    %% Visualização de perfil com sub-itens
    B2 --> B2_3[1.2.3 Visualização de perfil]
    B2_3 --> B2_3_1[1.2.3.1 Meus Anúncios]
    B2_3 --> B2_3_2[1.2.3.2 Minhas Conversas]
    B2_3 --> B2_3_3[1.2.3.3 Anúncios em que participou]
    
    %% Outros itens da Gestão de Perfis
    B2 --> B2_4[1.2.4 Status da conta - inativo, ativo, etc]
    
    %% Gestão de Endereços com sub-itens
    B2 --> B2_5[1.2.5 Gestão de Endereços]
    B2_5 --> B2_5_1[1.2.5.1 Criar Endereço]
    B2_5 --> B2_5_2[1.2.5.2 Busca de LatLong pelo endereço apresentado]
    B2_5 --> B2_5_3[1.2.5.3 Atualizar Endereço]
    B2_5 --> B2_5_4[1.2.5.4 Envio de Comprovante de Residência]
    B2_5_4 --> B2_5_4_1[1.2.5.4.1 Gerar PresignUrl]
    B2_5_4 --> B2_5_4_2[1.2.5.4.2 Subir Comprovante de Residência]
    
    %% Informações de Universidade
    B2 --> B2_6[1.2.6 Informações de Universidade]
    B2_6 --> B2_6_1[1.2.6.1 Atualizar Informações de Universidade]
    B2_6 --> B2_6_2[1.2.6.2 Subir Declaração de Vínculo]
    B2_6_2 --> B2_6_2_1[1.2.6.2.1 PresignUrl para Declaração de Vínculo]

```

***
# Anúncios
```mermaid
flowchart LR
    A[2.Raiz de Agregado Anúncio]

    %% Tipos Fixos após a Raiz de Agregado
    A --> B1[2.1 Tipos Fixos: Beleza, Eletrônicos, Eventos, Moda, Oportunidades de Trabalho, Outros, Pets, Imóveis, Serviços, Brinquedos, Veículos]

    %% Anúncio e SubCategoria como filhos de Tipos Fixos
    B1 --> B2[2.1.1 Anúncio]
    B1 --> B3[2.1.2 SubCategoria]

    %% Anúncio com Operações
    B2 --> B2_1[2.1.1.1 Criação]
    B2 --> B2_2[2.1.1.2 Busca]
    B2 --> B2_3[2.1.1.3 Edição]
    B2 --> B2_4[2.1.1.4 Comunicação]

    %% Detalhes de Criação para Anúncio
    B2_1 --> B2_1_1[2.1.1.1.1 Descrição Geral do Anúncio: Descrição detalhada, Fotos, Tipo de anúncio - busca ou oferta, Preço - se aplicável]
    B2_1 --> B2_1_2[2.1.1.1.2 Dono do Anúncio: Deverá ser informado na criação e relacionado com o anúncio e o anúncio adicionado na lista de anúncios da conta]
    
    %% Endereço com sub-itens em Criação
    B2_1 --> B2_1_3[2.1.1.1.3 Endereço e Localização]
    B2_1_3 --> B2_1_3_1[2.1.1.1.3.1 Endereço completo]
    B2_1_3 --> B2_1_3_2[2.1.1.1.3.2 Buscar LatLong a partir de endereço completo]
    B2_1_3 --> B2_1_3_3[2.1.1.1.3.3 Buscar endereço completo a partir de LatLong]
    B2_1_3 --> B2_1_3_4[2.1.1.1.3.4 Validar se endereço faz parte do território brasileiro]

    %% Status do Anúncio em Criação
    B2_1 --> B2_1_4[2.1.1.1.4 Status do Anúncio:
        - Em Análise
        - Ativo
        - Expirado
        - Finalizado
        - Recusado
        - Denunciado]
    B2_1_4 --> B2_1_4_1[2.1.1.1.4.1 Criar anúncio como Em Análise]
    B2_1_4_1 --> B2_1_4_1_1[2.1.1.1.4.1.1 Enviar evento para uma fila para análise posterior]

    %% Busca de Anúncio com detalhes
    B2_2 --> B2_2_1[2.1.1.2.1 Busca por Id]
    B2_2 --> B2_2_2[2.1.1.2.2 Busca com Filtro e Paginação]
    B2_2_2 --> B2_2_2_1[2.1.1.2.2.1 Busca por Proximidade - raio]
    B2_2_2 --> B2_2_2_2[2.1.1.2.2.2 FullTextSearch por Título]
    B2_2_2 --> B2_2_2_3[2.1.1.2.2.3 Busca por Localidade - cidade, município, bairro]
    B2_2_2 --> B2_2_2_4[2.1.1.2.2.4 Busca por Tipo]
    B2_2_2 --> B2_2_2_5[2.1.1.2.2.5 Busca por Subcategoria]

    %% Restrições na Busca
    B2_2 --> B2_2_3[2.1.1.2.3 Restrições]
    B2_2_3 --> B2_2_3_1[2.1.1.2.3.1 Somente anúncios com status ativo devem ser retornados]
    B2_2_3 --> B2_2_3_2[2.1.1.2.3.2 Pode buscar somente por tipo OU subcategoria, nunca ambos]
    B2_2_3 --> B2_2_3_3[2.1.1.2.3.3 Pode buscar somente por lat long ou por endereço completo, nunca ambos]
    B2_2_3 --> B2_2_3_4[2.1.1.2.3.4 Paginação não pode ter mais de 30 itens por página]

    %% Edição de Anúncio com novos detalhes
    B2_3 --> B2_3_1[2.1.1.3.1 Atualizar Endereço]
    B2_3 --> B2_3_2[2.1.1.3.2 Atualizar Detalhes, Títulos, Descrição, etc.]
    B2_3 --> B2_3_3[2.1.1.3.3 Fotos do Anúncio]
    B2_3_3 --> B2_3_3_1[2.1.1.3.3.1 Upload - Gerar Presign Url do tipo MultiPart Upload]
    B2_3_3 --> B2_3_3_2[2.1.1.3.3.2 Alterar Fotos do Anúncio]
    B2_3 --> B2_3_4[2.1.1.3.4 Fluxo de Aprovação - Somente para usuários Admin e Role Moderador]
    B2_3_4 --> B2_3_4_1[2.1.1.3.4.1 Aprovar - trocar status para Ativo]
    B2_3_4 --> B2_3_4_2[2.1.1.3.4.2 Declinar - trocar status para Recusado]
    B2_3 --> B2_3_5[2.1.1.3.5 Adicionar Denúncia]
    B2_3 --> B2_3_6[2.1.1.3.6 Fluxo de Denúncia - Somente para usuários Admin e Role Moderador]
    B2_3_6 --> B2_3_6_1[2.1.1.3.6.1 Reportar - trocar status para Denunciado]
    B2_3 --> B2_3_7[2.1.1.3.7 Expirar Anúncio - feito via schedule em um worker ou procedure]
    B2_3 --> B2_3_8[2.1.1.3.8 Finalizar Anúncio - pode ser feito por Admin ou pelo Dono do Anúncio]

    %% Comunicação em Anúncio
    B2_4 --> B2_4_1[2.1.1.4.1 Implementar Serviço de Mensagens]

    B2_4 --> B2_4_2[2.1.1.4.2 Configurar SignalR]
    B2_4_2 --> B2_4_2_1[2.1.1.4.2.1 Hub de Comunicação]
    B2_4_2 --> B2_4_2_2[2.1.1.4.2.2 Endpoints de Conexão e Desconexão]
    B2_4_2 --> B2_4_2_3[2.1.1.4.2.3 Eventos de Envio e Recebimento de Mensagens]
    B2_4_2 --> B2_4_2_4[2.1.1.4.2.4 Validação de Usuário Logado]

    %% Conversa em Comunicação
    B2_4 --> B2_4_3[2.1.1.4.3 Conversa]
    B2_4_3 --> B2_4_3_1[2.1.1.4.3.1 Associar Entidade de Chat aos Usuários Envolvidos]
    B2_4_3 --> B2_4_3_2[2.1.1.4.3.2 Envio e Recebimento de Mensagem]
    B2_4_3 --> B2_4_3_3[2.1.1.4.3.3 Armazenamento de Mensagem e Atualizar Histórico da Conversa]
    B2_4_3 --> B2_4_3_4[2.1.1.4.3.4 Notificação ao Destinatário]
    B2_4_3 --> B2_4_3_5[2.1.1.4.3.5 Exibição de Mensagens para os Usuários Envolvidos]

    %% SubCategoria com Criação e Edição
    B3 --> B3_1[2.1.2.1 Criação: Nome, Nome em Português, Categoria Raiz, Status - Ativa, Inativa]

    %% Edição de SubCategoria com filhos
    B3 --> B3_2[2.1.2.2 Edição]
    B3_2 --> B3_2_1[2.1.2.2.1 Mudança de Status: Ativo/Inativo]
    B3_2 --> B3_2_2[2.1.2.2.2 Mudança de Nomes]

    %% Restrições para SubCategoria
    B3 --> B3_3[2.1.2.3 Restrições]
    B3_3 --> B3_3_1[2.1.2.3.1 Não pode estar duplicada no mesmo tipo raiz]
    B3_3 --> B3_3_2[2.1.2.3.2 Não pode mudar o tipo raiz da categoria]
    B3_3 --> B3_3_3[2.1.2.3.3 Inativar a subcategoria inativará todos os anúncios daquela subcategoria; ativar reativará de volta]

```

# Infraestrutura
```mermaid
flowchart LR
    %% Infraestrutura do Projeto
    A[3.Infraestrutura do Projeto]

    %% Banco de Dados e Autenticação
    A --> A1[3.1 Supabase]
    
    %% Banco de Dados no Supabase
    A1 --> A1_1[3.1.1 Banco de Dados]
    A1_1 --> A1_1_1[3.1.1.1 Configuração e Estrutura de Tabelas]
    A1_1 --> A1_1_2[3.1.1.2 Instalação da Extensão Realtime Table]
    A1_1 --> A1_1_3[3.1.1.3 Instalação da Extensão PostGIS]
    A1_1 --> A1_1_4[3.1.1.4 Criação de Índices de Busca]
    
    %% Autenticação no Supabase
    A1 --> A1_2[3.1.2 Autenticação]
    A1_2 --> A1_2_1[3.1.2.1 Configuração de Autenticação com Google]
    A1_2 --> A1_2_2[3.1.2.2 Regras de Acesso e Permissões]

    %% Gerenciamento de Código e Integração Contínua
    A --> A2[3.2 Gerenciamento de Código e Integração Contínua]
    A2 --> A2_1[3.2.1 GitHub]
    
    %% Gitflow e Proteção de Branches no GitHub
    A2_1 --> A2_1_1[3.2.1.1 Gitflow]
    A2_1 --> A2_1_2[3.2.1.2 Regras de Proteção de Branches]

    %% GitHub Actions para Testes e Builds
    A2_1 --> A2_1_3[3.2.1.3 GitHub Actions]
    A2_1_3 --> A2_1_3_1[3.2.1.3.1 Configuração de Workflows de Testes Automatizados]
    A2_1_3 --> A2_1_3_2[3.2.1.3.2 Execução de Pipelines de Build e Testes]

    %% Ambiente de Desenvolvimento Local
    A --> A3[3.3 Ambiente de Desenvolvimento Local]
    A3 --> A3_1[3.3.1 .NET Aspire e Docker]
    A3_1 --> A3_1_1[3.3.1.1 Configuração do Ambiente .NET Aspire]
    A3_1 --> A3_1_2[3.3.1.2 Integração com o Projeto]
    A3_1 --> A3_1_3[3.3.1.3 Configuração do Projeto Seguindo DDD e CQRS]
    A3_1 --> A3_1_4[3.3.1.4 Integrar Projeto Frontend no Aspire]

    %% Projeto Assíncrono
    A --> A4[3.4 Projeto Assíncrono]

    %% Mensageria com RabbitMQ
    A4 --> A4_1[3.4.1 RabbitMQ]
    A4_1 --> A4_1_1[3.4.1.1 Configuração de Filas para Mensagens Assíncronas]
    A4_1 --> A4_1_2[3.4.1.2 Configuração de Exchanges para Distribuição de Mensagens]

    %% Tolerância a Falhas e Retry no RabbitMQ
    A4_1 --> A4_1_3[3.4.1.3 Configuração de Tolerância a Falhas e Retry]

    %% Criação de Workers
    A4 --> A4_2[3.4.2 Criação de Workers]
    A4_2 --> A4_2_1[3.4.2.1 Definição de Responsabilidades dos Workers]
    A4_2 --> A4_2_2[3.4.2.2 Implementação de Processamento Assíncrono]

```

# Testes
```mermaid
flowchart LR
    %% EAP de Testes
    T[4. Testes]

    %% Testes Unitários
    T --> T1[4.1 Testes Unitários]
    T1 --> T1_1[4.1.1 Testes de Domínio]
    T1 --> T1_2[4.1.2 Testes de UseCases]
    T1 --> T1_3[4.1.3 Testes de Serviços]
    T1 --> T1_5[4.1.5 Cobertura de Código]

    %% Testes de Usabilidade
    T --> T3[4.3 Testes de Usabilidade]
    T3 --> T3_1[4.3.1 Testes de Acessibilidade]
    T3 --> T3_2[4.3.2 Testes de Navegação]
    T3 --> T3_3[4.3.3 Testes de Experiência do Usuário]
    T3 --> T3_4[4.3.4 Testes de Feedback e Interatividade]
```