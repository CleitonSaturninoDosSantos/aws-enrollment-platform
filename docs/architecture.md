# Arquitetura proposta — Portal de matrículas AWS

**Status:** estudo de caso acadêmico em equipe. Esta documentação consolida decisões de arquitetura; não representa uma implantação ativa nem um ambiente de produção.

## Contexto e objetivo

O portal da Escola Tech Protagon precisa suportar campanhas de matrícula com picos de acesso sem transformar indisponibilidade no último passo da jornada do aluno. O objetivo é distribuir a camada web, escalar a capacidade e proteger os dados de matrícula.

## Visão lógica

~~~mermaid
flowchart TD
    STUDENT[Aluno / Secretaria] --> COG[Amazon Cognito]
    COG --> ALB[Application Load Balancer]
    subgraph VPC["Amazon VPC · duas zonas"]
      ALB --> ASG[Auto Scaling Group · EC2 t3.micro · 2 a 6]
      ASG --> RDS[(Amazon RDS for MySQL · Multi-AZ)]
      ASG --> S3[Amazon S3 · documentos privados]
      S3 --> TEX[Amazon Textract]
    end
    ASG -. métricas .-> CW[Amazon CloudWatch]
    CW --> SNS[Amazon SNS]
    TA[AWS Trusted Advisor] -. recomendações .-> OPS[Revisão operacional e de custos]
    IAM[Grupo IAM da equipe autorizada] --> CONSOLE[Console AWS · menor privilégio]
~~~

O desenho acima representa os componentes e as relações propostas. O fluxo de autenticação deve ser detalhado no protótipo de aplicação antes de qualquer implantação; a presença de Cognito no diagrama não significa que um User Pool ou integração de ALB já exista.

## Componentes e responsabilidades

| Componente | Responsabilidade proposta | Decisão / ressalva |
| --- | --- | --- |
| Amazon VPC | Isolar a aplicação e distribuir recursos em duas zonas. | ALB em sub-redes públicas; aplicação e banco em sub-redes privadas. |
| Application Load Balancer | Receber HTTPS e distribuir requisições para destinos saudáveis. | Definir health check, certificado, listeners e política TLS antes do deploy. |
| EC2 Auto Scaling | Executar a camada web com capacidade elástica. | Linha de base acadêmica: instâncias t3.micro, mínimo 2 e máximo 6. Validar CPU, memória, conexões e latência antes de manter esse tipo. |
| Amazon Cognito | Autenticar alunos e usuários da secretaria na aplicação. | Autorização por perfil deve ser aplicada também na API, não apenas na interface. |
| IAM | Controlar acesso administrativo aos recursos AWS. | O grupo IAM da secretaria é para pessoas que realmente precisam acessar o console/serviços AWS. Não substitui as contas Cognito dos usuários do portal. |
| Amazon RDS for MySQL Multi-AZ | Persistir matrículas e dados transacionais. | Banco em sub-redes privadas, criptografia e acesso de rede restrito à camada de aplicação. |
| Amazon S3 | Armazenar documentos enviados. | Bucket privado, criptografia, políticas de menor privilégio e ciclo de vida a definir. |
| Amazon Textract | Extrair campos de documentos quando houver caso de uso aprovado. | Revisar qualidade da extração e prever validação humana; não tratar OCR como decisão final. |
| CloudWatch e SNS | Métricas, alarmes e notificações operacionais. | Definir alarmes de latência, erros, saturação, saúde dos destinos e falhas de processamento. |
| Trusted Advisor | Recomendações de custo, segurança, desempenho e resiliência conforme o plano da conta. | É uma fonte de recomendações; não substitui observabilidade nem resposta a incidentes. |

## Identidade e menor privilégio

Há duas fronteiras diferentes:

1. **Identidade da aplicação:** alunos e usuários da secretaria autenticam-se no Cognito. A aplicação deve validar token, expiração e perfil, e a API deve autorizar cada operação.
2. **Administração da nuvem:** um grupo IAM da equipe autorizada pode receber permissões administrativas estritamente necessárias para operar recursos AWS. Esse grupo não deve ser usado como mecanismo de login do aluno no portal.

A política IAM final depende das tarefas administrativas reais. Não conceder permissões amplas como AdministratorAccess por conveniência. Preferir ações e recursos específicos, MFA e revisão periódica de acesso.

## Segurança de rede e dados

- Expor somente o Application Load Balancer; manter EC2 e RDS sem endereço público.
- Permitir no Security Group do banco apenas a origem da camada de aplicação e a porta necessária.
- Usar IAM Roles para EC2 acessar S3 e serviços AWS; não armazenar chaves estáticas no User Data ou no repositório.
- Criptografar dados em repouso e em trânsito, restringir acesso ao bucket e registrar operações relevantes.
- Definir retenção, descarte e acesso aos documentos de matrícula antes de tratar dados reais.
- Separar autenticação de autorização: o token identifica o usuário, mas a API ainda precisa verificar o que seu perfil pode fazer.

## Disponibilidade, capacidade e custos

A faixa de 2 a 6 instâncias é uma hipótese inicial do estudo. O tipo t3.micro deve ser tratado como baseline econômico, não como capacidade comprovada para uma campanha. O dimensionamento final depende de teste de carga, perfil de requisições, memória, conexões com RDS e tempo de resposta.

O TCC registrou uma estimativa acadêmica de **US$ 376,56 por mês** no AWS Pricing Calculator. Esse número não é cotação atual nem custo observado em produção. Região, tráfego, armazenamento, transferência de dados, NAT, logs, retenção, Textract e opções de RDS podem alterar significativamente o total.

## Limitações e decisões em aberto

- Não há template IaC, aplicação, banco ou recursos provisionados neste repositório.
- O fluxo exato de autenticação Cognito, os grupos/claims e a autorização na API precisam ser implementados e testados.
- A estratégia de saída de rede privada (NAT Gateway, endpoints VPC ou combinação) deve ser comparada por custo e necessidade.
- Backup, restauração, RPO/RTO, retenção de documentos e estratégia de recuperação precisam de critérios explícitos.
- A estimativa financeira deve ser refeita antes de qualquer implantação.

## Referências oficiais

- [Amazon EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [Amazon RDS Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-identity-pools.html)
- [AWS Trusted Advisor](https://docs.aws.amazon.com/awssupport/latest/user/trusted-advisor.html)
- [Amazon Textract](https://docs.aws.amazon.com/textract/latest/dg/what-is.html)
