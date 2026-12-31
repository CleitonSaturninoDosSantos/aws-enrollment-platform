[![Portal de matrículas na AWS · Cleiton Saturnino](capa.svg)](https://cleitonsaturninodossantos.github.io/#kadmus)

# Meu TCC com a equipe Kadmus · Portal de matrículas na AWS


[Minha simulação](https://cleitonsaturninodossantos.github.io/#kadmus) · [Arquitetura](docs/architecture.md) · [Meu perfil](https://github.com/CleitonSaturninoDosSantos) · [English](#english)

**Se a campanha trouxer muitos alunos e a página travar na hora de confirmar a matrícula, o que a escola ganhou com os acessos?**

Foi assim que encarei minha parte no TCC de AWS re/Start, Inteligência Artificial e No Code, na **Escola da Nuvem**, em 2026. Trabalhei com a equipe Kadmus no caso da Escola Tech Protagon. No cenário que recebemos, a escola hospedava o site em um servidor local e esperava picos de acesso durante as campanhas de matrícula.

## O que apresentei

Fiquei responsável por apresentar **o negócio e o problema**. Parti do caminho de quem viu o anúncio, entrou no site, preencheu o formulário e tentou enviá-lo. A escola já tinha investido para trazer esse aluno até ali. Para mim, perder a matrícula no último passo era o risco mais importante a discutir.

Levei essa preocupação para o desenho da solução com a equipe. Precisávamos suportar o pico, preservar as informações do aluno e reduzir a quantidade de servidores depois da campanha.

## Como desenhamos a solução

~~~mermaid
flowchart TD
 A[Aluno] --> B[Application Load Balancer]
 B --> C[EC2 privada na zona A]
 B --> D[EC2 privada na zona B]
 C --> E[(RDS MySQL Multi-AZ)]
 D --> E
 C --> F[S3 para documentos]
 D --> F
 F --> G[Textract]
~~~

- Para a entrada do site, propusemos Route 53, CloudFront e AWS WAF. Distribuímos a camada web em uma VPC com sub-redes públicas e privadas em duas zonas de disponibilidade.
- Escolhemos o Application Load Balancer e um grupo de Auto Scaling de **2 a 6 instâncias EC2 t3.micro**. Assim poderíamos aumentar a capacidade durante as inscrições e voltar ao mínimo depois.
- Para as matrículas, propusemos RDS MySQL Multi-AZ. Para os arquivos, separamos o armazenamento no S3 da extração de informações com Textract.
- No desenho de acesso, distinguimos o login no portal com Cognito das permissões administrativas na AWS com IAM. Incluímos métricas no CloudWatch e alertas via SNS.

## Que decisão eu tomaria no pico

Na [demonstração](https://cleitonsaturninodossantos.github.io/#kadmus), comparo três valores de capacidade desejada. Com 1, fico abaixo do mínimo. Com 4, fico dentro da faixa. Com 7, ultrapasso o máximo definido. Esse exercício me permite explicar os limites da configuração. Para descobrir quantos alunos o portal atenderia, eu precisaria de um teste de carga.

Eu acompanharia o tempo de resposta e a proporção de formulários concluídos. Se a aplicação chegasse a seis instâncias e os envios continuassem lentos, conferiria as conexões e a carga do banco antes de sugerir mais servidores.

## O que entregamos

Apresentamos uma proposta acadêmica de arquitetura e uma estimativa de **US$ 376,56 por mês** no AWS Pricing Calculator para o cenário da Virgínia do Norte. Desse total, US$ 285,07 correspondiam ao RDS. Por isso eu começaria a revisão de custos pelas premissas do banco. Esses números pertencem ao exercício de 2026. Não medi despesas de produção nem publiquei uma aplicação da escola neste repositório.

[Plano de validação](docs/validation-plan.md) · [Código da simulação](https://github.com/CleitonSaturninoDosSantos/cleitonsaturninodossantos.github.io/blob/main/index.html) · [LinkedIn](https://www.linkedin.com/in/cleitonsaturnino/)

### Quando o custo do banco faria sentido?

O RDS representa **75,7%** do orçamento mensal estimado (285,07 ÷ 376,56). O requisito que justificaria a redundância seria retomar as matrículas após uma falha de zona sem esperar pela restauração manual de um backup. Antes de aprovar a proposta, eu perguntaria à escola quanto tempo o portal pode ficar indisponível e quantas inscrições confirmadas ela admite perder.

Eu compararia uma configuração Single-AZ com a Multi-AZ usando a mesma carga de pico. Mediria o tempo até a primeira matrícula concluída após a falha e conciliaria os protocolos já confirmados com os registros no banco. Também revisaria classe, armazenamento e custo incremental da redundância. Os US$ 285,07 incluem o banco inteiro. Ainda não medi a recuperação nem estimei o preço da alternativa.

## English

I presented the business problem for the Kadmus team's AWS re/Start capstone at Escola da Nuvem. I followed the student's journey from an ad to the final enrollment form and helped design a two-zone AWS architecture. We proposed EC2 Auto Scaling and RDS Multi-AZ. Our USD 376.56 monthly figure was a classroom estimate. In [my demo](https://cleitonsaturninodossantos.github.io/?lang=en#kadmus), I explain the capacity limits we chose.

---

[← AWS Cloud Labs](https://github.com/CleitonSaturninoDosSantos/aws-cloud-labs) · [Meu perfil](https://github.com/CleitonSaturninoDosSantos) · [CRM de Carreira →](https://github.com/CleitonSaturninoDosSantos/career-crm-automation)
