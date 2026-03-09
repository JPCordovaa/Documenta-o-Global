Comandos necessários para o Git-Flow no dia a dia

-- Criação e Clonagem de novas Branches

git clone <url-repositorio>

Clona o repositório remoto para sua máquina.

git branch -a

Mostra todas as branches disponíveis.

git checkout -b nova-branch

Cria e já muda para a nova branch baseada na atual.

git checkout -b nova-branch origin/nome-branch

Cria uma branch local baseada em uma branch remota.

git checkout -b nova-branch nome-branch-base

Cria nova branch usando outra branch local como base.

git checkout -b nova-branch nome-da-tag

Cria uma branch com base no conteúdo da tag.

git checkout --orphan nova-branch

Cria branch sem histórico de commits.

-- Merge/Rebase e resolução de Conflitos:

git merge nome-da-branch

Une outra branch à branch atual, preservando o histórico.

Observação: É importante deixar claro que, durante o merge, ambas as branches recebem da outra, tudo o que não estiver em seu próprio histórico de Commits.

git rebase nome-da-branch

Reaplica seus commits no topo de outra branch, deixando o histórico linear.

git branch -d nome-da-branch

Remove a branch local se ela já tiver sido mesclada.

git cherry-pick <hash-do-commit>

Copia um commit específico para a branch atual.

git cherry-pick <hash1> <hash2> <hash3>

Aplica vários commits selecionados.

git cherry-pick <commit-inicial>^..<commit-final>

Aplicar intervalo de commits

git cherry-pick -n <hash-do-commit>

Aplicar commit sem criar commit automático

git cherry-pick --continue

Continuar o cherry-pick após resolver conflitos

git cherry-pick --skip

Ignora o commit atual em conflito.

git log

Ver hash de commits para cherry-pick

