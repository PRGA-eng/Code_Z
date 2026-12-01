Ele utiliza apenas 3 agentes com papéis bem definidos, evita complexidade desnecessária e torna a comunicação entre eles mait visível durante a apresentacao: 1. O Problema e a Arquitetura dos Agentes

Problema resolvido: Automatizar o atendimento inicial de uma empresa de tecnologia, identificando o tipo de problema do cliente (Técnico ou Financeiro), acionando o especialista correto e formulando uma resposta final padronizada.
• Agente Orquestrador (Principal): Recebe a mensagem do cliente, analisa a intenção, decide qual especialista deve atuar, repassa os dados e consolida a resposta final.
• Agente Especialista Técnico: Recebe problemas de sistema, acesso ou bugs, consulta uma base de conhecimento técnica e gera o diagnóstico/solução.
• Agente Especialista Financeiro: Recebe dúvidas sobre faturas, reembolsos ou planos, verifica as regras financeiras e gera a orientação adequada.
   

2. Como Acontece a Comunicação Entre os Agentes

Na implementação abaixo, a comunicação ocorre por troca de mensagens estruturadas (dicionários/JSON) em memória. Cada mensagem trafega com metadados explícitos:
• remetente: Quem enviou a mensagem.
• destinatario: Quem deve processar a tarefa.
• conteudo: O texto da solicitação ou a resposta técnica.
• status: O estado do processamento (ex: pendente, resolvido).
Isso simula protocolos reais de sistemas multiagentes (como FIPA-ACL) e facilita a auditoria no terminal durante a demonstração.
