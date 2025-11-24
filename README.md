# requisitos-prioridades---senseCare
um painel mostrando informações de alata, media, baixa, prioridade sobre ações funções e entre outros do projeto
SenseCare — Leitura do Quadro de Requisitos e Prioridades
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Este repositório contém a especificação inicial e o resumo de requisitos do projeto SenseCare, extraídos do quadro de prioridades fornecido. O projeto tem como objetivo principal monitorar sinais fisiológicos de pacientes por meio de uma pulseira conectada a um aplicativo móvel, fornecendo alertas e suporte aos enfermeiros para ações rápidas e registro de histórico.

Imagem do quadro de prioridades (referência): /mnt/data/c6201b0d-65d4-4199-8c45-0f19b1e8011a.png

Visão geral

O SenseCare é um sistema composto por dispositivos vestíveis (pulseira), um aplicativo móvel e uma plataforma de gerenciamento para enfermeiros e para visualização e registro de informações dos pacientes. O foco inicial é o monitoramento de batimentos cardíacos, geração de alertas críticos, registro de localização e gestão de pedidos do paciente, com sincronização confiável entre dispositivos e backend.

Principais atores

Paciente: pessoa que utiliza a pulseira e envia sinais fisiológicos e solicitações para o sistema.

Enfermeiro: profissional responsável por monitorar os pacientes, receber alertas, registrar atendimentos e gerenciar a operação via aplicativo ou plataforma.

Funcionalidades organizadas por prioridade
Prioridade alta

Cadastro de paciente e cadastro de enfermeiro com registro de documento de identidade

Permitir criação segura de contas para pacientes e para enfermeiros, com vínculo ao documento de identificação do usuário.

Monitoramento de batimentos cardíacos

Coleta em tempo real dos batimentos e transmissão para o aplicativo e servidor.

Registro de paciente e registro de enfermeiro

Registros iniciais e atualizações de dados pessoais e clínicos.

Registro e atualização de localização dos pacientes e dos enfermeiros

Rastreio de localização para permitir atendimento e organização de equipes.

Gestão de pedidos do paciente

Interface para pacientes criarem pedidos ou solicitações (por exemplo, auxílio, medicamentos, chamadas).

Integração pulseira e aplicativo móvel

Comunicação confiável entre a pulseira e o aplicativo do celular.

Alertas especiais

Gatilhos configuráveis para situações críticas que exijam intervenção imediata.

Histórico de batimentos

Armazenamento cronológico dos batimentos para consulta e análise.

Avisos quando o enfermeiro está ocupado ou indisponível

Indicação de status do enfermeiro para roteamento de atendimentos.

Prioridade média

Login para pacientes e login para enfermeiros

Autenticação segura para acesso ao sistema com separação de perfis e permissões.

Exportação de históricos

Exportar registros de batimentos e eventos em formatos padrão para relatórios e análise externa.

Ajuste de sincronização

Ferramentas para configuração de sincronização entre dispositivo e servidor, tolerância a falhas de conexão.

Configurações operacionais por perfil

Permitir ajustes de parâmetros para todos os usuários, para pacientes ou para enfermeiros individualmente.

Alertas gerais

Plataforma de notificações para eventos menos críticos ou informativos.

Avisos sobre medicamentos

Lembretes e notificações associadas à administração de medicamentos.

Prioridade baixa

Registro detalhado do paciente no sistema com documento de identificação

Informações complementares e validações extras.

Análise de tendências

Ferramentas de análise que identifiquem padrões nos sinais ao longo do tempo.

Emissão de relatórios avançados semanais e mensais

Relatórios que consolidem indicadores para gestão e tomada de decisão.

Painel analítico

Dashboard com métricas, gráficos e visão consolidada do estado dos pacientes.

Histórico consolidado de pacientes e enfermeiros

Armazenamento e visualização de todo o histórico de interações e eventos.

Monitoramento de outros sinais além de batimentos

Suporte a novos sensores como oxigenação, temperatura e outros.

Integração com plataformas externas

Conectores para sistemas hospitalares, prontuários eletrônicos e serviços terceirizados.

Suporte a múltiplos sensores adicionais

Arquitetura que permita adicionar sensores extras ao ecossistema.
