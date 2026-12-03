# Git e GitHub (prática)
> 📘 Repositório de estudo · programa Catalisa · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

Testando meus conhecimentos com versionamento de código 

## O que pratiquei aqui
- Projeto Spring Boot mínimo usado para praticar commits, branches e push no GitHub
- Dependências padrão (JPA, validação, PostgreSQL, Lombok) só com a classe `GitGitHubApplication` e um teste de contexto

## Stack
- Java 11 · Spring Boot 2.7.5 · Spring Data JPA · PostgreSQL · Lombok · Bean Validation · Maven

## Como rodar
Exige PostgreSQL em `localhost:5432` (banco `git_gitHub`, ver `application.properties`):
```bash
./mvnw spring-boot:run
```

## Por onde começar a ler
- [`src/main/java/com/example/GitGitHub/GitGitHubApplication.java`](src/main/java/com/example/GitGitHub/GitGitHubApplication.java) — única classe do projeto
- [`src/main/resources/application.properties`](src/main/resources/application.properties) — configuração do banco

## O que eu faria diferente hoje
- Usar um fluxo com branches curtas e pull requests, como hoje faço nos projetos principais.
- Remover dependências sem uso (banco, JPA) deste projeto de exercício.
