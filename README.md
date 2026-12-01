O sistema utiliza apenas 3 agentes com papéis bem definidos, evita complexidade desnecessária e torna a comunicação entre eles mait visível durante a apresentacao: 1. O Problema e a Arquitetura dos Agentes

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

3. Código-Fonte Completo (sistema_multiagente.py)

O código utiliza Python puro (sem depender de chaves de API pagas para não travar na hora da apresentação, mas estruturado de forma idêntica a frameworks como CrewAI ou AutoGen).                                    
4. Roteiro para Apresentação da Dupla

Para garantir nota máxima nos critérios de avaliação, dividam a apresentação em 4 passos rápidos:
1. Introdução (Integrante 1): Explicar o problema escolhido e mostrar como a responsabilidade foi dividida (1 Orquestrador + 2 Especialistas), destacando por que não foram criados agentes inúteis.
2. Arquitetura e Comunicação (Integrante 2): Mostrar a classe Mensagem no código e explicar que os agentes não compartilham variáveis globais bagunçadas, mas sim trocam objetos estruturados contendo remetente, destinatário e contexto.
3. Demonstração ao Vivo (Integrante 1): Rodar o script no terminal. O log [COMUNICAÇÃO] Agente_Orquestrador ---> Agente_Tecnico deixará visualmente óbvio para o professor que os agentes estão colaborando.
4. Encerramento (Integrante 2): Mostrar o caso de teste 3 (fallback), provando que o sistema também sabe lidar com entradas fora do escopo dos especialistas sem quebrar
