# Prévia 23 a 29/11/2026 — para aprovação

Criada em 22/11/2026. 35 pins 20001–20035, cinco por dia às 09:30, 09:31, 09:32, 09:33 e 09:34 America/Sao_Paulo. Fontes finais: manifest.json e review.json. Galeria index.html; imagens finais em final/; legendas.md e weekly_campaign_2026-11-23.csv.

Três dias exclusivamente de Natal: 24, 26 e 28/11. O usuário autorizou especificamente: “Manter três dias de Natal e autorizar 18 retomadas”. Os 47 produtos natalinos estavam nas últimas cinco prévias; seleção priorizou 11 usados em 02/11 e sete em 09/11, sem produtos da semana16/11. IDs em selection-exceptions.json. Os outros24 produtos estão fora das cinco campanhas19/10,26/10,02/11,09/11 e16/11. Sem repetição interna entre42 produtos.

14 fotos oficiais Shopify e21 novas imagens de ambientes geradas nativamente, preservando produtos e variantes. Pins1/4 fotos;2 ambiente;3 ambiente com texto;5 dois produtos da mesma coleção em metades iguais. O split20035 foi normalizado a partir da divisão y817; demais y768. O conjunto comercial de44 bolas aparece conforme fotografia oficial, com parte das unidades visíveis; não se afirma que todas44 estão expostas na imagem. Inspeção visual em photos-review.jpg e generated-review.jpg e relatórios generation-*.json.

Validação:35 imagens1000×1500,42 produtos disponíveis ao vivo, zero erros de texto/datas/links/coleções/repetições não autorizadas; títulos até52 caracteres e descrições até343. Frase exata Enviamos para todo o Brasil. 🇧🇷, hashtags terminando#Brasil, cupomPINTEREST10 conformeYever, CTA e português brasileiro.73 referências locais da galeria válidas. Ver validation.json,history-audit.json,live-link-validation.json e gallery-validation.json.

Semana anterior16–22/11:35/35 confirmados individualmente por API Pinterest, conteúdo igual ao aprovado; cinco faltantes recuperados na execução45030594704. Prova em preview-2026-11-16/nov22-publication-verification.json. Não republicar19001–19035.

Correção de intervalo implantada separadamente no GitHub no commit013a2ef6140f480596b398fdfcafffe4164346da. Garante mínimo60s após confirmação anterior em início atrasado e retomada; usa histórico persistido.10/10 testes, revisão independente e simulação de loop com reinício aprovados. GitHubcron pode atrasar o início; não prometer pontualidade absoluta. Ver interval-fix-report.json e scheduling-deployment.json.

ESTADO: PRÉVIA PARA APROVAÇÃO. Campanha ainda NÃO aplicada ao GitHub; aprovação da exceção natalina não é aprovação de conteúdo. A autorização permanente cobre aplicar campanhas já aprovadas, não esta nova prévia antes da aprovação.

Simulação GitHub45031833148 concluída com sucesso em22/11,sem publicação. Correção de intervalos confirmada no remoto.


### Campanha23–29/11/2026 aprovada e aplicada em22/11
Aprovação explícita: “Ficou perfeita, prévia aprovada! Pode aplicar no GitHub para começar amanhã dia23/11,5pins por dia até domingo dia29/11,das9h30às9h34.” Commit 580fcbf83746126a1d930c0ea36384ec499fb174 — https://github.com/lojachiquehome-art/pinterest-automation-chiquehome/commit/580fcbf83746126a1d930c0ea36384ec499fb174.35pins20001–20035,cinco/dia23–29/11,09:30,09:31,09:32,09:33,09:34 America/Sao_Paulo. Natal24/11,26/11,28/11;mantidas18retomadas autorizadas,demais24produtos fora das últimas5prévias.35imagens e metadados remotos conferidos;sete simulações diárias passaram;histórico anterior preservado;workflowativo;autenticação real Pinterest chiquehomeHTTP200. Correção de mínimo60s entrepins013a2ef mantida;GitHubcron pode atrasar início,não prometer pontualidade absoluta. Nenhum pin disparado antecipadamente. Esta seção substitui todos os estados anteriores de aprovação pendente. Ver staged-validation.json,auth-validation.json e github-publication-receipt.json. Fontes finais:pinterest_automation/output/preview-2026-11-23/manifest.json e review.json.


### Fechamento23–29/11 em29/11/2026
Auditoria inicial15/35publicados;20faltantes20016–20035 recuperados após falhasOAuth401 por refresh token expirado no segredoGitHub. Credencial local válida da mesma conta atualizouPINTEREST_TOKEN_JSON conforme autorização anterior. Execuções 46278520371,46278982517,46279452025,46279915481 concluídas com sucesso. Todos35pins20001–20035confirmados individualmente porAPIHTTP200 com título,descrição e link iguais àprévia aprovada. Sem duplicação. Ver preview-2026-11-23/nov29-publication-verification.json. RenovaçãoOAuth real testada e credencial atualizada novamente noGitHub;acesso válido até2026-12-29T15:50:14.363Z,renovação informada até2027-01-28T15:47:54.000Z. Horários iniciaisGitHub continuam sujeitos a atrasos;intervalo mínimo60s mantido. Não republicar20001–20035.
