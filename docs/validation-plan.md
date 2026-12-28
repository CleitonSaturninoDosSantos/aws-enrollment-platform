# Plano de validação — Portal de matrículas

**Status:** critérios propostos. Nenhum dos cenários abaixo foi executado contra uma implantação AWS neste repositório.

## Matriz de aceitação

| Área | Cenário | Resultado esperado | Evidência necessária |
| --- | --- | --- | --- |
| Rede | Tentar acessar EC2 e RDS diretamente da internet. | Acesso público bloqueado. | Regras de Security Groups, rotas e sub-redes. |
| Autenticação | Login de aluno e usuário da secretaria pelo Cognito. | Token válido emitido e sessão expirada rejeitada. | Testes de autenticação e logs sem dados sensíveis. |
| Autorização | Aluno tenta executar operação administrativa. | API nega a operação. | Testes de autorização por perfil. |
| IAM | Usuário da secretaria acessa apenas os serviços necessários ao seu trabalho na AWS. | Ações fora da política são negadas. | Simulação IAM e revisão da política efetiva. |
| Disponibilidade | Perda de uma instância em uma AZ. | ALB deixa de enviar tráfego ao destino não saudável e ASG repõe capacidade conforme configuração. | Eventos do ASG, saúde do Target Group e métricas. |
| Escalabilidade | Campanha sintética aumenta a demanda. | ASG escala entre 2 e 6 sem ultrapassar limites; aplicação mantém SLO definido. | Teste de carga, métricas e latência. |
| Banco | Failover Multi-AZ. | Aplicação restabelece conexões e não perde transações confirmadas além do RPO definido. | Logs de failover e teste de recuperação. |
| Documentos | Upload e extração de documento de teste. | Objeto permanece privado; Textract retorna resultado revisável. | Política S3, logs e amostra sintética. |
| Operação | Alarmes de erro, latência e saturação. | Notificação chega ao canal operacional. | Alarmes CloudWatch e entrega SNS. |
| Custos | Recalcular o cenário na região de destino. | Estimativa documentada com premissas de tráfego, retenção e transferência. | Exportação do Pricing Calculator. |

## Sequência recomendada

1. Validar identidade, perfis e autorização da API antes de abrir acesso a usuários.
2. Validar rede privada, Security Groups, IAM Roles e criptografia.
3. Executar teste de carga com dados sintéticos e confirmar se t3.micro atende ao SLO.
4. Exercitar perda de instância, perda de zona e failover do banco.
5. Testar upload, leitura e extração de documentos sem usar dados pessoais reais.
6. Revisar alarmes, backups, restauração, custos e procedimentos de resposta.

## Critérios de aceite para uma futura implantação

- Nenhum banco ou servidor de aplicação acessível diretamente pela internet.
- Autorização aplicada na API para cada perfil, não apenas na interface.
- Capacidade testada dentro do intervalo de 2 a 6 instâncias.
- Backup e restauração demonstrados.
- Alarmes e notificações testados.
- Estimativa de custo atualizada e aprovada antes do deploy.

## Evidências disponíveis hoje

O repositório documenta o estudo de caso e a proposta de arquitetura. Não contém aplicação executável, template CloudFormation/CDK/Terraform, resultados de teste de carga ou evidências de recursos AWS ativos. Esses itens são próximos incrementos, não entregas já concluídas.
