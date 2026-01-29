# 🌱 **Primeiro Contato: Spring**

## 📁 **Módulo 1: Hello World**

### ✅ **Criando seu primeiro projeto Spring Boot**

---

#### 📚 **Documentação Oficial**
- [Spring.io](https://spring.io/)

#### 🚀 **Gerador de Projetos**
- [Spring Initializr](https://start.spring.io/)

---

#### ⚙️ **Comandos Úteis**

| Comando | Descrição |
|---------|-----------|
| `mvn spring-boot:run` | Executa a aplicação Spring Boot |
| `mvn spring-boot:help` | Exibe ajuda sobre o plugin Spring Boot Maven |

```bash
# Executar aplicação
mvn spring-boot:run

# Ajuda do plugin
mvn spring-boot:help
```

---

#### 📁 **Estrutura do Projeto**
```
src/
├── main/
│   ├── java/
│   │   └── dev/
│   │       └── vepo/
│   │           └── backoffice/
│   │               └── visita/
│   │                   └── VisitaApplication.java
│   └── resources/
│       ├── application.properties
│       ├── templates/
│       └── static/
└── test/
    └── java/
        └── dev/
            └── vepo/
                └── backoffice/
                    └── visita/
                        └── VisitaApplicationTests.java
```

---

#### ✅ **Checklist de Progresso**
- [x] Criar projeto via Spring Initializr
- [x] Configurar dependências básicas
- [x] Executar aplicação com Maven
- [x] Acessar documentação oficial