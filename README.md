# Portal de matrículas na AWS

**TCC em equipe · AWS re/Start · Escola da Nuvem**

[Cleiton Saturnino dos Santos](https://github.com/CleitonSaturninoDosSantos) · [Simulação interativa](https://cleitonsaturninodossantos.github.io/#kadmus) · [English](#english)

## Como manter o portal disponível quando uma campanha atrai muitos alunos ao mesmo tempo?

No TCC do AWS re/Start, analisei como os picos de acesso durante as campanhas da Escola Tech Protagon poderiam interromper as inscrições. Meu foco foi entender o que a indisponibilidade significava para o aluno que tentava concluir a matrícula e para a escola que investia na divulgação.

### Minha contribuição

Apresentei o problema de negócio e expliquei o impacto das falhas na jornada do aluno. Com a equipe Kadmus, participei da proposta de arquitetura e da estimativa de custos. Nosso trabalho foi um estudo acadêmico, sem implantação em produção.

### Como desenhamos a arquitetura

```mermaid
flowchart LR
 A[Aluno] --> B[Application Load Balancer]
 B --> C[EC2 na zona A]
 B --> D[EC2 na zona B]
 C --> E[(RDS MySQL Multi-AZ)]
 D --> E
 C --> F[Amazon S3]
 D --> F
```

Propusemos distribuir a aplicação entre duas zonas de disponibilidade e ajustar a capacidade de **2 a 6 instâncias EC2**. Para reduzir o impacto de uma falha no banco, incluímos o RDS MySQL Multi-AZ. Para os arquivos, escolhemos o Amazon S3.

### Como eu validaria

Eu acompanharia o tempo de resposta e a proporção de matrículas concluídas. Se a aplicação chegasse a seis instâncias e continuasse lenta, compararia a latência do balanceador com a carga e as conexões do banco antes de recomendar mais servidores.

[Explorar três cenários com dados simulados](https://cleitonsaturninodossantos.github.io/#kadmus) · [Código da demonstração](https://github.com/CleitonSaturninoDosSantos/cleitonsaturninodossantos.github.io/blob/main/index.html)

## English

**Enrollment portal · Team capstone**

I analyzed how downtime could interrupt enrollment and presented the business impact. With the Kadmus team, I helped design a two-zone AWS architecture using EC2 Auto Scaling and RDS Multi-AZ. In this academic study, I would track both response times and completed enrollments.

[Try the interactive example](https://cleitonsaturninodossantos.github.io/?lang=en#kadmus) · [All five projects](https://github.com/CleitonSaturninoDosSantos) · [LinkedIn](https://www.linkedin.com/in/cleitonsaturnino/)
