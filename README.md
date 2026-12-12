# terraform-github

Учебный проект: управление ресурсами GitHub средствами Terraform(Infrastructure as Code). Практическая работа №13, дисциплина«Инструменты DevOps».

Terraform управляет репозиторием devops-terraform-lab и его настройками:защита ветки main, коллаборатор с правом записи, webhook событий issuesи pull_request.
# Использование

- Установите Terraform версии 1.6 или новее:https://developer.hashicorp.com/terraform/install

- Настройте токен GitHub (classic) с областью public_repo(для управления защитой ветки дополнительно требуется read:org):

- read -r -s -p 'GitHub token: ' GITHUB_TOKENexport GITHUB_TOKEN

- Скопируйте шаблон значений и подставьте свои данные:

- cp terraform.tfvars.example terraform.tfvars

- Инициализируйте проект и загрузите провайдер:

- terraform init

- Рассчитайте и просмотрите план:

- terraform plan -out=lab.tfplanterraform show lab.tfplan

- Примените проверенный план:

- terraform apply lab.tfplan

# Примечания

- Для новой инфраструктуры имя репозитория должно быть свободно.
- Для существующей инфраструктуры требуется исходный файл состоянияterraform.tfstate либо импорт ресурсов (terraform import).
- terraform.tfvars, файлы состояния и сохранённые планы не включаютсяв Git (см. .gitignore).