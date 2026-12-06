# COVIL Security Assurance (CSA)

**A segurança não deve ser presumida pela existência de mecanismos de proteção, mas sustentada por evidências experimentais de sua eficácia.**

Versão 0.1 — proposta pública em desenvolvimento.

## Origem e propósito

A iniciativa nasce da necessidade de proteger os usuários do console COVIL contra pacotes submetidos por terceiros, inclusive autores mal-intencionados. A existência de assinatura, inspeção estática ou isolamento não comprova, por si só, que essas barreiras funcionam. A CSA estabelece uma metodologia independente para avaliar a eficácia, as limitações e o risco residual de mecanismos de segurança.

O primeiro objeto de avaliação é o COVIL Inspect. A metodologia não depende dele e pode ser aplicada a consoles, carteiras, autoridades de identidade, protocolos, formatos de pacote e ferramentas externas.

## Princípios

- Se não podemos compreender, não podemos confiar: insuficiência material não equivale a conformidade.
- Evidência antes de confiança: alegações precisam de sustentação proporcional ao risco.
- Independência: o mecanismo avaliado não determina sozinho o próprio sucesso.
- Reprodutibilidade: versões, configuração, artefatos e critérios devem ser identificáveis.
- Defesa em profundidade: detecção, contenção, prevenção e recuperação são propriedades distintas.
- Proporcionalidade: limitações intrínsecas não são automaticamente falhas; riscos materiais não resolvidos não devem ser ocultados.
- Segurança da experimentação: autorização, isolamento, dados sintéticos, cotas e ausência de impacto em terceiros.
- Divulgação responsável: transparência metodológica não exige publicação de material perigoso ou vulnerabilidades ainda abertas.

## Arquitetura institucional

| Componente | Responsabilidade |
|---|---|
| CSA (este repositório público) | Define alegações, metodologia, critérios e formato de resultados |
| CSL (COVIL Security Laboratory, operação privada) | Executa campanhas, mantém controles, gabaritos e evidências |
| Objeto avaliado | Produz resultados sob condições registradas |
| Responsável pela decisão | Avalia suficiência e aceita ou rejeita risco residual explicitamente |

A infraestrutura de laboratório deve ser separada da produção. A CSA não é um certificador acreditado, não promete segurança absoluta e não integra obrigatoriamente a cadeia de publicação de pacotes.

## Documentação

- [Metodologia experimental](docs/methodology.md)
- [Modelo de ameaças e catálogo inicial](docs/threat-model.md)
- [Critérios e métricas](docs/evaluation.md)
- [Modelo de relatório](templates/experiment-report.md)
- [Política de segurança e divulgação](SECURITY.md)
- [Contribuição](CONTRIBUTING.md)

## Primeira campanha

Congelar a versão avaliada do Inspect, executar controles benignos e adversariais seguros, comparar pareceres com referências independentes e registrar lacunas antes de propor mudanças. A campanha inicial não constitui certificação nem autoriza testes em serviços de terceiros.

Nenhum resultado de eficácia é reivindicado por esta publicação fundadora. A licença de reutilização será definida pelo mantenedor.
