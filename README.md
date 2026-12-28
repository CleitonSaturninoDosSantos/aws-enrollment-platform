# Portal de matrículas na AWS

**TCC em equipe · AWS re/Start · Escola da Nuvem**

[Cleiton Saturnino dos Santos](https://github.com/CleitonSaturninoDosSantos) · [Simulação interativa](https://cleitonsaturninodossantos.github.io/#kadmus) · [English](#english)

## O que acontece se a campanha funcionar e o portal de matrículas cair?

Foi a partir dessa pergunta que apresentei o problema da Escola Tech Protagon no TCC do **AWS re/Start, Inteligência Artificial e No Code**, da Escola da Nuvem, em 2026. Trabalhei com a equipe Kadmus em um estudo de caso sobre uma instituição de ensino cuja infraestrutura local tinha dificuldade para absorver picos de acesso.

### Minha parte no projeto

Analisei o problema do ponto de vista da escola e do aluno. A escola já havia investido para atrair interessados. Se o formulário parasse de responder no momento do envio, o aluno poderia desistir justamente na última etapa. Por isso, eu avaliaria o sucesso da campanha também pelas matrículas concluídas.

### O que propusemos em equipe

Participei do desenho de uma arquitetura na AWS. Nosso objetivo era manter o portal disponível durante as campanhas e reduzir a capacidade quando a demanda diminuísse.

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

- **Rede e aplicação.** Propusemos uma Amazon VPC com sub-redes públicas e privadas em duas zonas. O Application Load Balancer distribuiria o tráfego entre instâncias EC2. Definimos uma faixa de **2 a 6 instâncias** no Auto Scaling.
- **Matrículas e documentos.** Incluímos o RDS MySQL Multi-AZ para a continuidade do banco, o S3 para os arquivos e o Amazon Textract para extrair informações de documentos.
- **Operação.** Previmos o acompanhamento de métricas no CloudWatch e notificações pelo SNS.

### Quanto estimamos e como eu avaliaria a solução

Com o AWS Pricing Calculator, chegamos a **US$ 376,56 por mês** para o cenário do TCC. Esse valor é uma estimativa acadêmica. Não houve cobrança de produção medida neste estudo.

Eu compararia o tempo de resposta com a proporção de matrículas concluídas. Se o portal continuasse lento com seis instâncias, investigaria as conexões e a carga do banco antes de aumentar o limite. Na simulação do portfólio, mostro como interpretar os limites de capacidade.

[Explorar três cenários com dados simulados](https://cleitonsaturninodossantos.github.io/#kadmus) · [Código da demonstração](https://github.com/CleitonSaturninoDosSantos/cleitonsaturninodossantos.github.io/blob/main/index.html)

## English

**Enrollment portal · Team capstone**

At Escola da Nuvem, I presented the enrollment problem for the Kadmus team's AWS re/Start capstone. I traced the impact of downtime from the campaign to the final form submission. We proposed a two-zone AWS architecture with EC2 Auto Scaling and RDS Multi-AZ. Our USD 376.56 monthly figure was a classroom estimate from AWS Pricing Calculator. We did not measure production costs.

[Try the interactive example](https://cleitonsaturninodossantos.github.io/?lang=en#kadmus) · [All five projects](https://github.com/CleitonSaturninoDosSantos) · [LinkedIn](https://www.linkedin.com/in/cleitonsaturnino/)

## Documentação técnica

- [Arquitetura proposta](docs/architecture.md) — VPC, ALB, Auto Scaling, RDS Multi-AZ, Cognito, IAM, S3, Textract e operação.
- [Plano de validação](docs/validation-plan.md) — critérios para identidade, menor privilégio, disponibilidade, escala, banco e documentos.

**Maturidade:** proposta acadêmica em equipe. Não há infraestrutura provisionada nem aplicação executável neste repositório.
