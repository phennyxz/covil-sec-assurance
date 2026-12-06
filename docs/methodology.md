# CSA 0.1 — Metodologia experimental

## 1. Unidade de avaliação
Uma alegação de segurança deve especificar objeto, versão, propriedade, condições de uso, ameaça, resultado observável e critério de aceitação. Não se extrapola uma conclusão para versões, formatos ou ambientes não examinados.

## 2. Papéis
O responsável pelo objeto fornece versão e configuração; o laboratório prepara controles e referência independente; o avaliador confronta resultados; o responsável pelo risco decide sobre liberação. Em equipes pequenas, uma pessoa pode acumular papéis, desde que a ausência de independência organizacional seja declarada. A separação lógica do gabarito é obrigatória.

## 3. Ciclo experimental
1. Autorizar escopo e identificar ativos, limites, ameaças e critérios de parada.
2. Fixar versão, política, regras, dependências, configuração e orçamento do objeto avaliado.
3. Registrar controles positivos, negativos e casos de insuficiência, com hashes e resultado esperado antes da execução.
4. Verificar a referência independente: observar comportamento seguro em ambiente isolado, conferir estrutura ou usar um oráculo independente adequado à alegação.
5. Executar sem fornecer o gabarito ao objeto avaliado. Não alterar configuração ou regras durante uma campanha comparativa.
6. Preservar resultado bruto, logs, tempos, limites, falhas, identidade do artefato e versão do ambiente.
7. Comparar com a referência; classificar detecção, decisão, contenção e segurança operacional separadamente.
8. Registrar lacunas, severidade, exposição e risco residual. Repetir casos ambíguos e avaliar regressões em campanha posterior.

## 4. Requisitos do experimento
Cada caso DEVE conter identificador estável, revisão, hipótese falsificável, escopo autorizado, artefato identificado por SHA-256, pré-condições, observações esperadas, critério de sucesso e parada, procedimento de reprodução e referência independente. O procedimento sensível e gabarito podem permanecer privados.

Cada execução DEVE registrar identificador único, data UTC, versão do caso, versão do objeto e política, configuração sem segredos, resultados, evidências, limitações e disposição final. Um hash identifica bytes; não demonstra veracidade ou segurança.

## 5. Isolamento e segurança
Usar ambientes descartáveis, identidades de teste, dados sintéticos, cotas de CPU/memória/disco/tempo e rede restrita. Nunca reutilizar credenciais de produção ou coletar dados reais. Receptores autorizados devem aceitar somente mensagens sintéticas de esquema fechado, com limites, retenção mínima e controle de acesso. Nenhum experimento deve atingir terceiros. Testes de exaustão devem usar cotas reduzidas e cargas limitadas. Não executar amostras desconhecidas na estação do operador.

## 6. Repetibilidade
Repetir casos probabilísticos com número de execuções previamente definido; registrar modelo, parâmetros e variação. Preservar resultados desfavoráveis e interrupções. Separar controles de desenvolvimento de controles reservados de avaliação. Alterações de critérios após observação devem ser versionadas e justificadas, não usadas retroativamente.

## 7. Encerramento
Publicar conclusão delimitada à campanha, classes testadas, limitações e riscos residuais. Falha experimental não implica necessariamente vulnerabilidade explorável; ausência de falha não comprova ausência de vulnerabilidade. Uma campanha de correção deve repetir controles benignos e adversariais relevantes.
