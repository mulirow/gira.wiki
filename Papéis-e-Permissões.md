O controle de acesso do sistema segue o modelo RBAC. Os usuários são categorizados em três níveis de permissão.

### 1. Usuário Padrão
Nível de acesso atribuído a qualquer conta que faça login com sucesso utilizando o e-mail da instituição.
- Permissões: Visualizar catálogo de recursos, criar solicitações de reserva, visualizar o status das próprias solicitações e cancelar reservas futuras pendentes ou aprovadas.
- Restrições: Não possui acesso administrativo nem visibilidade sobre solicitações de terceiros.

### 2. Gestor
Atribuído a coordenadores, técnicos ou docentes responsáveis por um ou mais espaços.
- Permissões: CRUD sobre recursos, aprovar ou rejeitar solicitações e realizar bloqueios de horários de reserva. Possui autoridade apenas sobre os espaços aos quais foi atribuído.
- Restrições: Não pode criar novos espaços nem atribuir cargos a outros usuários.

### 3. Administrador
Nível máximo de acesso ao sistema, voltado à equipe de TI ou administração central do centro acadêmico.
- Permissões: CRUD sobre espaços, atribuir e revogar privilégios de Gestor para qualquer usuário no sistema.