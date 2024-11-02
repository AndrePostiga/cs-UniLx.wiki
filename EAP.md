Nesta página contem todas as EAPS do projeto por tipo

# Contas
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

***
# Anúncios
```mermaid
flowchart LR
    A[Raiz de Agregado Anúncio]

    %% Tipos Fixos após a Raiz de Agregado
    A --> B1[Tipos Fixos: Beleza, Eletrônicos, Eventos, Moda, Oportunidades de Trabalho, Outros, Pets, Imóveis, Serviços, Brinquedos, Veículos]

    %% Anúncio e SubCategoria como filhos de Tipos Fixos
    B1 --> B2[Anúncio]
    B1 --> B3[SubCategoria]

    %% Anúncio com Operações
    B2 --> B2_1[Criação]
    B2 --> B2_2[Busca]
    B2 --> B2_3[Edição]
    B2 --> B2_4[Comunicação]

    %% Detalhes de Criação para Anúncio
    B2_1 --> B2_1_1[Descrição Geral do Anúncio: Descrição detalhada, Fotos, Tipo de anúncio - busca ou oferta, Preço - se aplicável]
    B2_1 --> B2_1_2[Dono do Anúncio: Deverá ser informado na criação e relacionado com o anúncio e o anúncio adicionado na lista de anúncios da conta]
    
    %% Endereço com sub-itens em Criação
    B2_1 --> B2_1_3[Endereço e Localização]
    B2_1_3 --> B2_1_3_1[Endereço completo]
    B2_1_3 --> B2_1_3_2[Buscar LatLong a partir de endereço completo]
    B2_1_3 --> B2_1_3_3[Buscar endereço completo a partir de LatLong]
    B2_1_3 --> B2_1_3_4[Validar se endereço faz parte do território brasileiro]

    %% Status do Anúncio em Criação
    B2_1 --> B2_1_4[Status do Anúncio:
        - Em Análise
        - Ativo
        - Expirado
        - Finalizado
        - Recusado
        - Denunciado]
    B2_1_4 --> B2_1_4_1[Criar anúncio como Em Análise]
    B2_1_4_1 --> B2_1_4_1_1[Enviar evento para uma fila para análise posterior]

    %% Busca de Anúncio com detalhes
    B2_2 --> B2_2_1[Busca por Id]
    B2_2 --> B2_2_2[Busca com Filtro e Paginação]
    B2_2_2 --> B2_2_2_1[Busca por Proximidade - raio]
    B2_2_2 --> B2_2_2_2[FullTextSearch por Título]
    B2_2_2 --> B2_2_2_3[Busca por Localidade - cidade, município, bairro]
    B2_2_2 --> B2_2_2_4[Busca por Tipo]
    B2_2_2 --> B2_2_2_5[Busca por Subcategoria]

    %% Restrições na Busca
    B2_2 --> B2_2_3[Restrições]
    B2_2_3 --> B2_2_3_1[Somente anúncios com status ativo devem ser retornados]
    B2_2_3 --> B2_2_3_2[Pode buscar somente por tipo OU subcategoria, nunca ambos]
    B2_2_3 --> B2_2_3_3[Pode buscar somente por lat long ou por endereço completo, nunca ambos]
    B2_2_3 --> B2_2_3_4[Paginação não pode ter mais de 30 itens por página]

    %% Edição de Anúncio com novos detalhes
    B2_3 --> B2_3_1[Atualizar Endereço]
    B2_3 --> B2_3_2[Atualizar Detalhes, Títulos, Descrição, etc.]
    B2_3 --> B2_3_3[Fotos do Anúncio]
    B2_3_3 --> B2_3_3_1[Upload - Gerar Presign Url do tipo MultiPart Upload]
    B2_3_3 --> B2_3_3_2[Alterar Fotos do Anúncio]
    B2_3 --> B2_3_4[Fluxo de Aprovação - Somente para usuários Admin e Role Moderador]
    B2_3_4 --> B2_3_4_1[Aprovar - trocar status para Ativo]
    B2_3_4 --> B2_3_4_2[Declinar - trocar status para Declinado]
    B2_3 --> B2_3_5[Adicionar Denúncia]
    B2_3 --> B2_3_6[Fluxo de Denúncia - Somente para usuários Admin e Role Moderador]
    B2_3_6 --> B2_3_6_1[Reportar - trocar status para Reportado]
    B2_3 --> B2_3_7[Expirar Anúncio - feito via schedule em um worker ou procedure]
    B2_3 --> B2_3_8[Finalizar Anúncio - pode ser feito por Admin ou pelo Dono do Anúncio]

    %% Comunicação em Anúncio
    B2_4 --> B2_4_1[Iniciar Conversa]
    B2_4_1 --> B2_4_1_1[Usuário Autenticado: apenas usuários logados podem iniciar conversas]
    B2_4_1 --> B2_4_1_2[Conversa Direta: apenas entre dono do anúncio e interessado]

    B2_4 --> B2_4_2[Mensagens]
    B2_4_2 --> B2_4_2_1[Envio de Mensagens: troca direta entre dono do anúncio e interessado]
    B2_4_2 --> B2_4_2_2[Recebimento em Tempo Real: atualizações em tempo real para ambas as partes]
    
    B2_4 --> B2_4_3[Armazenamento e Histórico]
    B2_4_3 --> B2_4_3_1[Armazenamento de Mensagens: salvar mensagens no banco de dados]
    B2_4_3 --> B2_4_3_2[Exibição de Histórico: consulta e exibição do histórico da conversa]

    %% SubCategoria com Criação e Edição
    B3 --> B3_1[Criação: Nome, Nome em Português, Categoria Raiz, Status - Ativa, Inativa]

    %% Edição de SubCategoria com filhos
    B3 --> B3_2[Edição]
    B3_2 --> B3_2_1[Mudança de Status: Ativo/Inativo]
    B3_2 --> B3_2_2[Mudança de Nomes]

    %% Restrições para SubCategoria
    B3 --> B3_3[Restrições]
    B3_3 --> B3_3_1[Não pode estar duplicada no mesmo tipo raiz]
    B3_3 --> B3_3_2[Não pode mudar o tipo raiz da categoria]
    B3_3 --> B3_3_3[Inativar a subcategoria inativará todos os anúncios daquela subcategoria; ativar reativará de volta]

```
