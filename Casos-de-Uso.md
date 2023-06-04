## Diagrama de Casos de Uso

A imagem abaixo representa o diagrama de casos de uso do Sistema de Judocas.

<img src="https://github.com/gishiki7/Sistema-de-Judocas/blob/d782acc6c1f967f1f04045ced4b6b66a04e32bf3/wiki/UseCaseDiagram.png">

---

## Especificações de Casos de Uso

### UC01 - Adicionar aluno

|Caso de Uso|UC01 - Adicionar aluno|
| :- | :- |
|Descrição|Insere as informações do aluno no sistema.|
|Ator|Secretário|
|Pré-condições|1. O Secretário iniciou o sistema e está na tela principal.|
|Fluxo normal|1. O Secretário seleciona a opção “Cadastrar Aluno” do sistema;<br>2. O Sistema exibe a tela de cadastro de alunos;<br>3. O Secretário insere os dados do Aluno no sistema;<br>4. O Secretário seleciona a opção “Confirmar Cadastro”;<br>5. O Sistema confirma a filiação do Aluno e fornece o número de filiado.|
|Fluxo alternativo|4.a Dados inválidos foram fornecidos:<br>4.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;<br>4.a.2 Retorna para o passo 2.<br><br>4.b Dados obrigatórios não foram fornecidos:<br>4.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>4.b.2 Retorna para o passo 2.|
|Pós-condições|1. O Sistema emite a carteira de filiado do Aluno.|

---

### UC02 - Buscar aluno

|Caso de Uso|UC02 - Buscar aluno|
| :- | :- |
|Descrição|Pesquisa por alunos cadastrados no sistema.|
|Ator|Secretário|
|Pré-condições|1. O Secretário iniciou o sistema e está na tela principal;<br>2. Já existem alunos cadastrados no sistema;<br>3. O secretário já sabe qual aluno vai buscar e alguns dados sobre ele.|
|Fluxo normal|1. O Secretário seleciona a opção “Pesquisar Aluno” no sistema;<br>2. O Sistema exibe a tela de busca de alunos;<br>3. O Secretário fornece ao sistema os dados que ele já sabe sobre o aluno;<br>4. O Secretário seleciona a opção “Buscar”;<br>5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis alunos que o Secretário estava procurando.|
|Fluxo alternativo|4.a O Sistema não encontrou nenhum Aluno com os dados informados:<br>4.a.1 O Sistema informa que nenhum aluno foi encontrado com os dados fornecidos<br>4.a.2 Retorna para o passo 2.|
|Pós-condições||

---

### UC03 – Atualizar aluno

|Caso de Uso|UC03 – Atualizar aluno|
| :- | :- |
|Descrição|Atualiza os dados pessoais de um aluno previamente cadastrado no sistema.|
|Ator|Secretário|
|Pré-condições|1. O Secretário iniciou o sistema e está na tela principal;<br>2. O aluno está cadastrado no sistema;<br>3. O Secretário sabe o número de registro do Aluno na Federação, ou sabe outras informações para que possa localizá-lo no sistema.|
|Fluxo normal|1. O Secretário seleciona a opção “Atualizar Aluno” no sistema;<br>2. O Sistema exibe a tela de atualização de alunos;<br>3. O Secretário fornece ao sistema o número de registro do Aluno a ser atualizado;<br>4. O Sistema exibe os dados do Aluno a ser atualizado;<br>5. O Secretário fornece os novos dados do Aluno;<br>6. O Secretário seleciona a opção “Atualizar Dados”;<br>7. O Sistema confirma a atualização dos dados do Aluno.|
|Fluxo alternativo|3.a. O Secretário não sabe o número de registro do Aluno:<br>3.a.1 O Secretário seleciona a opção “Procurar Aluno”;<br>3.a.2 O Sistema mostra a tela de busca de alunos;<br>3.a.3 O Secretário fornece ao sistema os dados que ele já sabe sobre o aluno;<br>3.a.4 O Secretário seleciona a opção “Buscar”;<br>3.a.5 De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis alunos que o Secretário estava procurando;<br>3.a.6 O Secretário seleciona o Aluno que procura atualizar;<br>3.a.7 O Sistema retorna para a tela de atualização do Aluno;<br>3.a.8. Retorna para o passo 4.<br><br>6.a Dados inválidos foram fornecidos:<br>6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;<br>6.a.2 Retorna para o passo 3.<br><br>6.b Dados obrigatórios não foram fornecidos:<br>6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>6.b.2 Retorna para o passo 3.|
|Pós-condições||

---
### UC04 – Apagar aluno

|Caso de Uso|UC04 – Apagar aluno|
| :- | :- |
|Descrição|Apaga o registro de um aluno do sistema.|
|Ator|Secretário|
|Pré-condições|1. O Secretário iniciou o sistema e está na tela principal;<br>2. O aluno está cadastrado no sistema;<br>3. O Secretário sabe o número de registro do Aluno na Federação, ou sabe outras informações para que possa localizá-lo no sistema.|
|Fluxo normal|1. O aluno ou professor solicita a exclusão do aluno;<br>2. O secretário seleciona a opção "Apagar Aluno" do sistema;<br>3. O secretário fornece ao sistema o número de registro do aluno a ser excluído;<br>4. O secretário confirma exclusão;<br>5. O sistema confirma exclusão do aluno.|
|Fluxo alternativo|3.a O secretário não sabe o número de registro do aluno:<br>3.a.1 O secretário seleciona a opção "Buscar Aluno";<br>3.a.2 O sistema mostra telas de busca de alunos;<br>3.a.3 O secretário informa dados que ele conhece sobre o aluno;<br>3.a.4 O sistema mostra uma lista de alunos correspondentes com a busca;<br>3.a.5 O secretário encontra o aluno desejado e obtém seu número de registro.<br><br>4.a O sistema não encontrou nenhum aluno com os dados fornecidos:<br>4.a.1 O sistema informa que nenhum aluno foi encontrado com os dados informados;<br>4.a.2 Retorna ao passo 3.|
|Pós-condições||

---

### UC05 - Adicionar professor

|Caso de Uso|UC05 - Adicionar professor|
| :- | :- |
|Descrição|Registra um professor no sistema.|
|Ator|Secretário|
|Pré-condições|1. O Secretário iniciou o sistema e está na tela principal.|
|Fluxo normal|1. O Secretário seleciona a opção “Cadastrar Professor”;<br>2. O Sistema exibe a tela de cadastro de professores;<br>3. O Secretário informa que o professor não possui registro de Aluno;<br>4. O Secretário fornece os dados do Professor ao Sistema;<br>5. O Secretário insere as Entidades em que o professor ministra aulas;<br>6. O Secretário seleciona a opção “Confirmar Cadastro”;<br>7. O Sistema confirma o cadastro do Professor e informa o número de filiado do mesmo.|
|Fluxo alternativo|3.a O Professor possui registro de Aluno:<br>3.a.1 O Secretário seleciona a opção “Buscar Aluno”;<br>3.a.2 O Sistema mostra a tela de busca de alunos;<br>3.a.3 O Secretário informa os dados que sabe sobre o Aluno que será promovido a Professor;<br>3.a.4 O Secretário seleciona a opção “Buscar”<br>3.a.5 O Sistema mostra uma lista de possíveis Alunos;<br>3.a.6 O Secretário seleciona o Aluno a ser promovido a Professor;<br>3.a.7 O Sistema retorna para a tela de cadastro de professores;<br>3.a.8. O Sistema exibe os dados do Aluno a ser promovido a professor;<br>3.a.9 Retorna para o passo 5.<br><br>6.a Dados inválidos foram fornecidos:<br>6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;<br>6.a.2 Retorna para o passo 2.<br><br>6.b Dados obrigatórios não foram fornecidos:<br>6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>6.b.2 Retorna para o passo 2.|
|Pós-condições|1. O Sistema emite a carteira de filiado do Professor.|

---

### UC06 - Buscar professor

|Caso de Uso|UC06 - Buscar professor|
| :- | :- |
|Descrição|Pesquisa por professores cadastrados no sistema.|
|Ator|Secretário|
|Pré-condições|1. O Secretário iniciou o sistema e está na tela principal;<br>2. Já existem professores cadastrados no sistema;<br>3. O secretário já sabe qual professor vai buscar e alguns dados sobre ele.|
|Fluxo normal|1. O Secretário seleciona a opção “Pesquisar Professor” no sistema;<br>2. O Sistema exibe a tela de busca de professores;<br>3. O Secretário fornece ao sistema os dados que ele já sabe sobre o professor;<br>4. O Secretário seleciona a opção “Buscar”;<br>5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis professores que o Secretário estava procurando.|
|Fluxo alternativo|4.a O Sistema não encontrou nenhum Professor com os dados informados:<br>4.a.1 O Sistema informa que nenhum professor foi encontrado com os dados fornecidos;<br>4.a.2 Retorna para o passo 2.|
|Pós-condições||

---

### UC07 – Atualizar professor

|Caso de Uso|UC07 – Atualizar professor|
| :- | :- |
|Descrição|Atualiza os dados pessoais de um professor previamente cadastrado no sistema.|
|Ator|Secretário|
|Pré-condições|1. O Secretário iniciou o sistema e está na tela principal;<br>2. O Secretário sabe o número de registro do Professor, ou sabe outras informações para que possa localizá-lo no sistema.|
|Fluxo normal|1. O Secretário seleciona a opção “Atualizar Professor” no sistema;<br>2. O Sistema exibe a tela de atualização de professores;<br>3. O Secretário fornece ao sistema os dados conhecidos do Professor a ser atualizado;<br>4. O Secretario seleciona a opção "Buscar";<br>5. O Sistema exibe os dados do Professor a ser atualizado;<br>6. O Secretário fornece os novos dados do Professor;<br>7. O Secretário seleciona a opção “Atualizar Dados”;<br>8. O Sistema confirma a atualização dos dados do Professor.|
|Fluxo alternativo|3.a. O Secretário não sabe o número de registro do Professor:<br>3.a.1 O Secretário seleciona a opção “Procurar Professor”;<br>3.a.2 O Sistema mostra a tela de busca de professores;<br>3.a.3 O Secretário fornece ao sistema os dados conhecidos sobre o professor;<br>3.a.4 O Secretário seleciona a opção “Buscar”;<br>3.a.5 De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis professores;<br>3.a.6 O Secretário seleciona o Professor que está procurando;<br> 3.a.7 O Sistema retorna para a tela de atualização de professores;<br>3.a.8. Retorna para o passo 4.<br><br>7.a Dados inválidos foram fornecidos:<br>7.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;<br>7.a.2 Retorna para o passo 2.<br><br>7.b Dados obrigatórios não foram fornecidos:<br>7.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>7.b.2 Retorna para o passo 2.|
|Pós-condições||

---

### UC08 – Apagar professor

|Caso de Uso|UC08 – Apagar professor|
| :- | :- |
|Descrição|Apaga o registro de um professor do sistema.|
|Ator|Secretário|
|Pré-condições|1. O Secretário iniciou o sistema e está na tela principal;<br>2. O professor está cadastrado no sistema;<br>3. O Secretário sabe o número de registro do professor na Federação, ou sabe outras informações para que possa localizá-lo no sistema.|
|Fluxo normal|1. O professor solicita sua exclusão;<br>2. O secretário seleciona a opção "Apagar Professor" do sistema;<br>3. O secretário fornece ao sistema o número de registro do professor a ser excluído;<br>4. O secretário confirma exclusão;<br>5. O sistema confirma exclusão do professor.|
|Fluxo alternativo|3.a O secretário não sabe o número de registro do professor:<br>3.a.1 O secretário seleciona a opção "Buscar Professor";<br>3.a.2 O sistema mostra telas de busca de professores;<br>3.a.3 O secretário informa dados que ele conhece sobre o professor;<br>3.a.4 O sistema mostra uma lista de professores correspondentes com a busca;<br>3.a.5 O secretário encontra o professor desejado e obtém seu número de registro.<br><br>4.a O sistema não encontrou nenhum professor com os dados fornecidos:<br>4.a.1 O sistema informa que nenhum professor foi encontrado com os dados informados;
4.a.2 Retorna ao passo 3.|
|Pós-condições||

---

### UC09 - Adicionar entidade

|Caso de Uso|UC09 - Adicionar entidade|
| :- | :- |
|Descrição|Registra uma Entidade no sistema.|
|Ator|Secretário|
|Pré-condições|1. O Secretário iniciou o sistema e está na tela principal;<br>2. O secretário possui as informações necessárias da entidade que o professor ministra aulas e ainda não está cadastrada no sistema.|
|Fluxo normal|1. O Secretário seleciona a opção “Cadastrar Entidade” no sistema;<br>2. O Sistema exibe a tela de cadastro de entidades;<br>3. O Secretário insere os dados da Entidade no Sistema;<br>4. O Secretário seleciona a opção “Confirmar Cadastro”;<br>5. O Sistema confirma o cadastro da Entidade.|
|Fluxo alternativo|4.a Dados inválidos foram fornecidos:<br>4.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;<br>4.a.2 Retorna para o passo 2.<br><br>4.b Dados obrigatórios não foram fornecidos:<br>4.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>4.b.2 Retorna para o passo 2.|
|Pós-condições||

---

### UC10 - Buscar entidade

|Caso de Uso|UC10 - Buscar entidade|
| :- | :- |
|Descrição|Pesquisa por entidades cadastradas no sistema.|
|Ator|Secretário|
|Pré-condições|1. O Secretário iniciou o sistema e está na tela principal;<br>2. Já existem entidades cadastradas no sistema;<br>3. O secretário já sabe qual entidade vai buscar e alguns dados sobre ela.|
|Fluxo normal|1. O Secretário seleciona a opção “Pesquisar Entidades” no sistema;<br>2. O Sistema exibe a tela de busca de entidades;<br>3. O Secretário fornece ao sistema os dados que ele já sabe sobre a entidade;<br>4. O Secretário seleciona a opção “Buscar”;<br>5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis entidadees que o Secretário estava procurando.|
|Fluxo alternativo|4.a O Sistema não encontrou nenhuma Entidade com os dados informados:<br>4.a.1 O Sistema informa que nenhuma Entidade foi encontrada com os dados fornecidos;<br>4.a.2 Retorna para o passo 2.|
|Pós-condições||

---

### UC11 – Atualizar entidade

|Caso de Uso|UC11 – Atualizar entidade|
| :- | :- |
|Descrição|Atualiza os dados de uma Entidade previamente cadastrada no sistema.|
|Ator|Secretário|
|Pré-condições|1. O Secretário iniciou o sistema e está na tela principal;<br>2. A entidade está cadastrada no sistema.|
|Fluxo normal|1. O Secretário seleciona a opção “Atualizar Entidade” no sistema;<br>2. O Sistema exibe a tela de busca de entidades;<br>3. O Secretário fornece ao sistema os dados que ele já sabe sobre a entidade a ser atualizada;<br>4. O Secretário seleciona a opção "Buscar";<br>5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis entidades;<br><br>6. O Secretário seleciona a Entidade que está procurando;<br>7. O Sistema exibe a tela de atualização de entidades;<br>8. O Sistema exibe os dados da Entidade a ser atualizada selecionada;<br>9. O Secretário fornece os novos dados da Entidade;<br>10. O Secretário seleciona a opção “Atualizar Dados”;<br>11. O Sistema confirma a atualização dos dados da Entidade.|
|Fluxo alternativo|10.a Dados inválidos foram fornecidos:<br>10.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos;<br>10.a.2 Retorna para o passo 2.<br><br>10.b Dados obrigatórios não foram fornecidos:<br>10.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>10.b.2 Retorna para o passo 2.|
|Pós-condições||

---

### UC12 – Apagar entidade

|Caso de Uso|UC12 – Apagar entidade|
| :- | :- |
|Descrição|Apaga o registro de uma entidade do sistema.|
|Ator|Secretário|
|Pré-condições|1. O Secretário iniciou o sistema e está na tela principal;<br>2. A entidade está cadastrada no sistema.|
|Fluxo normal|1. O secretário seleciona a opção "Apagar Entidade" do sistema;<br>2. O secretário fornece ao sistema o número de registro da entidade a ser excluído;<br>3. O secretário confirma exclusão<br>;4. O sistema confirma exclusão da entidade.|
|Fluxo alternativo|2.a O secretário não sabe o número de registro da entidade:<br>2.a.1 O secretário seleciona a opção "Buscar Entidade";<br>2.a.2 O sistema mostra telas de busca de entidades;<br>2.a.3 O secretário informa dados que ele conhece sobre a entidade;<br>2.a.4 O sistema mostra uma lista de entidades correspondentes com a busca;<br>2.a.5 O secretário encontra a entidade desejada e obtém seu número de registro.<br><br>3.a O sistema não encontrou nenhuma entidade com os dados fornecidos:<br>3.a.1 O sistema informa que nenhuma entidade foi encontrada com os dados informados;<br>3.a.2 Retorna ao passo 3.|
|Pós-condições||