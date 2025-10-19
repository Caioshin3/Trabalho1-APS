Antonio Caio Oliveira Nascimento 
Matrícula 555854

Ferramentas utilizadas: Obsidian, Lucid Chart, Plant UML.

(Interpretei que os casos de uso eram em texto como no exemplo)

Questão 1 — Caso de Uso: Realizar Pedido Online (E-commerce)

Atores: Cliente (primário), Sistema de Pagamento (externo), Sistema de Estoque (serviço interno).
Pré-condições: Cliente selecionou itens no carrinho; endereço de entrega informado; meios de pagamento habilitados.
Fluxo principal:

1. Cliente acessa carrinho e confirma itens.


2. Sistema solicita verificação de disponibilidade ao Sistema de Estoque.


3. Sistema calcula frete, impostos e total.


4. Cliente escolhe forma de pagamento e envia dados.


5. Sistema envia requisição ao Gateway de Pagamento.


6. Gateway autoriza pagamento → Sistema cria pedido, gera número e reduz estoque.


7. Sistema envia confirmação por e-mail e exibe página de sucesso.

Fluxos alternativos / Exceções:

2a. Item indisponível: sistema informa e oferece remover ou aguardar reposição; fluxo retorna ao passo 1.

5a. Pagamento negado: sistema informa motivo e solicita nova forma de pagamento; se não houver, cancela pedido.

4a. Cupom aplicado: recalcular total antes do passo 5 (estereótipo <<"extend">>).
Pós-condição: Pedido criado com status “Pago” ou “Aguardando pagamento”; cliente notificado; estoque atualizado (se pago).

Questão 1.2 — Caso de Uso: Cadastrar Novo Paciente (Clínica)

Atores: Recepcionista (primário) / Paciente (via portal).
Pré-condições: Usuário com acesso ao formulário; campos obrigatórios definidos; validação de unicidade (CPF).
Fluxo principal:

1. Abertura do formulário “Cadastrar Paciente”.


2. Preenchimento dos dados obrigatórios (nome, CPF, data de nascimento, contato, convênio).


3. Sistema valida unicidade do CPF e formato dos campos.


4. Sistema grava registro no banco e retorna ID do paciente.


5. Sistema exibe confirmação e gera ficha inicial.

Fluxos alternativos / Exceções:

3a. CPF já cadastrado: sistema exibe registro existente e pergunta se deseja atualizar (oferecer merge/atualização).

Validação falha: sistema marca campos inválidos e solicita correção.
Pós-condição: Paciente cadastrado com ID único; ficha inicial disponível.

Questão 1.3 — Caso de Uso: CRUD — LIVROS (Biblioteca Universitária)

Atores: Bibliotecário (administrador).
Pré-condições: Bibliotecário autenticado com permissão de gerenciamento; catálogo e políticas de exclusão configuradas.
Fluxos principais (por operação):

Create: Preencher dados do livro (título, autor, ISBN, ano, categoria) → validar → gravar e criar exemplar(s).

Read: Pesquisar por título/ISBN → retornar dados e disponibilidade.

Update: Alterar informações do livro/exemplar → validar → atualizar.

Delete: Solicitar exclusão → verificar pendências (empréstimos) → se nenhuma pendência, excluir; se houver, bloquear exclusão.
Fluxos alternativos / Exceções:

Delete com empréstimos ativos: operação bloqueada, sistema informa pendências e orienta procedimentos.
Pós-condição: Operação CRUD executada com logs de auditoria; catálogo atualizado.

Questão 1.4 — Caso de Uso: Emissão de Nota Fiscal Eletrônica (NF-e) — Supermercado

Atores: Operador/Caixa (primário), Sistema Emissor (interno), SEFAZ (externo), Sistema de Impressão/DANFE.
Pré-condições: Venda finalizada; produtos com NCM/CFOP cadastrados; certificado digital configurado (A1/A3).
Fluxo principal:

1. Sistema compõe XML da NF-e com itens, tributos, destinatário e valores.


2. Sistema assina digitalmente o XML com o certificado do emitente.


3. Sistema envia XML assinado para SEFAZ via WebService.


4. SEFAZ retorna autorização (protocolo) → sistema registra autorização.


5. Sistema gera DANFE (PDF) e vincula ao XML; armazena ambos.


6. Sistema disponibiliza XML/DANFE ao cliente (e-mail/portal).

Fluxos alternativos / Exceções:

3a. Rejeição pela SEFAZ (erro fiscal): sistema exibe motivo, registra rejeição e solicita correção de dados.

3b. Falha de comunicação: sistema coloca XML em fila de reenvio e notifica operador.
Pós-condição: NF-e autorizada armazenada com protocolo; DANFE gerado; fila de reenvio vazia ou em processamento.

Questão 1.5 — Caso de Uso: Emissão de Venda em PDF (Supermercado)

Atores: Operador de Caixa (primário), Cliente (destinatário).
Pré-condições: Venda finalizada e pagamento confirmado (ou registrando forma e condição de pagamento).
Fluxo principal:

1. Sistema registra pagamento e finaliza itens da venda.


2. Sistema monta documento (itens, preços, impostos, total).


3. Sistema gera PDF (recibo/DANFE simplificado) e salva repositório.


4. Sistema oferece opção de impressão e envio por e-mail.

Fluxos alternativos / Exceções:

Pagamento estornado antes da emissão: cancelar geração do PDF e registrar evento de estorno.
Pós-condição: PDF salvo e vinculado ao registro da venda; cliente recebe comprovante se solicitado.

Questão 1.6 — Caso de Uso: Emitir Relatório de Vendas (Sistema Comercial)

Atores: Gerente/Analista (primário), Sistema de Relatórios.
Pré-condições: Usuário autenticado com permissão; base de dados de vendas disponível e íntegra.
Fluxo principal:

1. Usuário seleciona filtros (período, loja, categoria, vendedor).


2. Sistema consulta e agrega dados (vendas, ticket médio, impostos).


3. Sistema exibe relatório em tela e possibilita exportação (PDF/CSV).

Fluxos alternativos / Exceções:

Consulta pesada: sistema oferece geração assíncrona (job) com link de download quando pronto.

Dados inconsistentes: sistema aponta registros problemáticos e sugere auditoria.
Pós-condição: Relatório gerado/exportado; logs de geração registrados.

**Questão 4:**
Diagrama de Classes: Reserva de Hotel

![[Screenshot_20251018-204151-676.png]]

Questão 5:
Diagrama de Classes: Sistema Acadêmico

![[Screenshot_20251018-204951-326.png]]

Questão 6:
Diagrama de Classes: Sistema de Biblioteca

![[Screenshot_20251018-211447-932.png]]

Questão 7:
Diagrama de Atividades: Processar Pedido de Compra

![[ZLJFRX9X4B_lKqnwWWIhqHjjQWb2my6MqCRxvDk1JhhxpJepYqNhqtWmddq4NipzbgKYCSOJ4_Zz-UOtCroQetfT5fcp5mHpbK1cg32dd7E1d60iPQMOPK_ZWYawFMKjAHl2M1br1-m5L9yvbJQ077EnINIb5VRF6k8jcrE9Jmtb0nQSeuwb4QfpwSW9nKleiLEqIJanbuyrlU_1.png]]

Questão 8:
Diagrama de Atividades: Agendar Consulta Médica 

![[ZPJ1Jjmy4CVlUOeHboz8V3p0WYXRYbeae8YLUX-SoJB2yQHZ9wBLlapLGrMkLPzWNwnsDc53sfMuZUoPd__-ZpsdFg26fh9Pu609vajo1IgSYVED3GXNwvy56yoorGqQ9XTebNKrsMmXbWt7-1q6_22AUQrIilSi3kr5SG15lv6YGln0s3-Ak0NxG1MkijadKYxPH0xxMXpViUMOJp.png]]

Questão 9:
Diagrama de Atividades: Inscrever-se em Curso Online

![[ZLN1Rjj64BtpAmQvc0BiN79JZ3I6uGG6siPmcjudkoDfskKEExjKx4A7VaH_mEYXw0Vq2_Gd_P8EboQhIZn41sB5tVVcpPkdrTkKKNFNX2fp3WItCJcbBUb58g06kWQkEqq27sBWI5Lr1e5M6RA0ydgJmREIoomHu0ngJyb9Gp4J6BvLMf6oWYZREzp_kVz3O6FVVXNx6XPLjVkKkl.png]]

Questão 10:
Diagrama de Sequência: Realizar Pagamento com Cartão 

![[Screenshot_20251018-214843-821.png]]

Questão 11:
Diagrama de Sequência: Registrar Novo Aluno

![[Screenshot_20251018-215107-053.png]]

Questão 12:
Diagrama de Sequência: Emitir Fatura de Pedido

![[Screenshot_20251018-215429-768.png]]

Questão 13:
Diagrama de Pacotes: Sistema de Vendas 

![[Screenshot_20251018-221344-223.png]]

Questão 14:
Diagrama de Pacotes: Sistema Acadêmico

![[Screenshot_20251018-221903-336.png]]

Questão 15:
Diagrama de Pacotes: Transporte Urbano 

![[Screenshot_20251018-222254-809.png]]

Questão 16:

Regras de Negócio (Clínica Médica):

Regra R1 — Cancelamento: Cancelamento gratuito até 24 horas antes; após este prazo aplicar taxa de no-show.
Aplicação: validação no agendamento e cálculo automático no caixa.

Regra R2 — Convênio: Atendimento por convênio exige autorização prévia; sem autorização, cobrar como particular.
Aplicação: verificar autorização antes de confirmar atendimento; bloqueio no caixa sem autorização.

Regra R3 — Reagendamento: Máximo 2 reagendamentos automáticos; a partir do 3º, requer intervenção manual da recepção.
Aplicação: controle no histórico de agendamento e alerta para operador.

Questão 17:

Lista de 10 Riscos (PDV de posto de combustível) + Mitigações:

Para cada risco: Risco — Impacto — Mitigação — Responsável (síntese).

1. Falha de comunicação com SEFAZ/SAT — Impacto: não emissão fiscal — Mitigação: fila de reenvio e modo offline com sync — Responsável: TI/Operações.


2. Fraude interna (alteração de preços) — Impacto: perda financeira — Mitigação: segregação de funções, logs imutáveis, aprovação para mudanças — Responsável: Gerência.


3. Falha na conciliação de cartões — Impacto: divergências financeiras — Mitigação: reconciliação automática, relatórios diários — Responsável: Financeiro.


4. Ransomware / malware — Impacto: indisponibilidade do PDV — Mitigação: backups offline, segmentação de rede, políticas de atualização — Responsável: Segurança da Informação.


5. Dados fiscais incorretos (NCM/CFOP) — Impacto: autuação fiscal — Mitigação: validação fiscal obrigatória e revisão por administrador — Responsável: Fiscal/Compliance.


6. Perda de dados (hardware) — Impacto: perda de vendas/histórico — Mitigação: backups, replicação e testes de restore — Responsável: TI.


7. Falha em integração com bombas (hardware) — Impacto: parada de vendas de combustível — Mitigação: monitoramento, redundância e fallback manual — Responsável: Operações/TI.


8. Divergência de caixa / estoque — Impacto: perdas financeiras — Mitigação: auditorias periódicas, reconciliação, alertas automáticos — Responsável: Auditoria/Operações.


9. Exposição de dados (LGPD) — Impacto: multas e reputação — Mitigação: criptografia, políticas de retenção, consentimento — Responsável: Data Protection Officer.


10. Falta de capacitação dos operadores — Impacto: erros operacionais — Mitigação: treinamentos periódicos, sandbox e documentação — Responsável: RH/Treinamento.

Questão 18 — Modelo de Domínio: Locadora de Veículos:

Entidades principais (atributos essenciais e relacionamentos):

Veículo (veiculoId, placa, modelo, chassi, kmAtual, status{Disponível, Alugado, Manutenção}, categoriaId)

Categoria (categoriaId, nome, tarifaDiaria, politicaQuilometragem)

Cliente (clienteId, nome, cpf, cnh, contato, inadimplente?)

Reserva (reservaId, clienteId, veiculoId, dataRetirada, dataDevolucaoPrevista, status)

Contrato (contratoId, reservaId, termos, franquiaSeguro, valorTotal)

Pagamento (pagamentoId, contratoId, valor, metodo, status)

Filial/Localizacao (filialId, endereco, telefone)
Relacionamentos (texto):

Cliente 1 — 0..* Reserva

Reserva 1 — 1 Veículo (ou 1..* se suportar múltiplos veículos)

Reserva 1 — 1 Contrato

Contrato 1 — 0..* Pagamento
Regras de domínio principais: bloquear reserva para cliente inadimplente; aplicar política de quilometragem por categoria; registrar histórico de manutenção para cada veículo.
Observação prática: modelar status de veículo e índices em placa, veiculoId e clienteId para buscas rápidas.