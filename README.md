# Portal de matrículas na AWS

**TCC em equipe · AWS re/Start · Escola da Nuvem**

[Cleiton Saturnino dos Santos](https://github.com/CleitonSaturninoDosSantos) · [Simulação interativa](https://cleitonsaturninodossantos.github.io/#kadmus) · [English](#english)

## Como manter o portal disponível quando uma campanha atrai muitos alunos ao mesmo tempo?

No estudo de caso da Escola Tech Protagon, a infraestrutura local tinha dificuldade para absorver picos de acesso. Para o candidato, uma página indisponível interrompe a matrícula. Para a instituição, fica difícil converter o investimento em divulgação em inscrições concluídas.

### Minha contribuição

Analisei o problema de negócio e apresentei o impacto da indisponibilidade na jornada de matrícula. Com a equipe Kadmus, participei da elaboração de uma proposta de arquitetura e estimativa de custos. O trabalho foi acadêmico e não incluiu uma implantação em produção.

### Como a solução funciona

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

A equipe propôs distribuir a aplicação em duas zonas e ajustar a capacidade de **2 a 6 instâncias**. O RDS Multi-AZ atende à necessidade de continuidade do banco. Arquivos ficam no S3. O limite de seis instâncias exige acompanhar a demanda durante a campanha.

### Como eu validaria

Se aumentar a quantidade de servidores não reduzir a espera, eu compararia a latência do balanceador com as conexões e a carga do banco. Também acompanharia o percentual de matrículas concluídas. Uma página que carrega pode esconder uma falha no envio final.

[Explorar três cenários com dados simulados](https://cleitonsaturninodossantos.github.io/#kadmus) · [Código da demonstração](https://github.com/CleitonSaturninoDosSantos/cleitonsaturninodossantos.github.io/blob/main/index.html)

## English

**Enrollment portal · Team capstone**

I presented the impact of downtime on prospective students and helped the Kadmus team design a two-zone AWS architecture. The proposal uses load balancing, EC2 Auto Scaling and RDS Multi-AZ. It was an academic design. The interactive example explores capacity limits.

[Try the interactive example](https://cleitonsaturninodossantos.github.io/?lang=en#kadmus) · [All five projects](https://github.com/CleitonSaturninoDosSantos) · [LinkedIn](https://www.linkedin.com/in/cleitonsaturnino/)
