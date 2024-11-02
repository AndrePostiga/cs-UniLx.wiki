Nesta página contem todas as EAPS do projeto por tipo

```mermaid
flowchart LR
    A[1. Contas]
    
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