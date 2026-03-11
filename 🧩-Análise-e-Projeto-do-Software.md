# Análise e Projeto do Software

## Projeto Arquitetural

<img width="460" height="834" alt="ArquiteturaKCalma" src="https://github.com/user-attachments/assets/8104e56f-1229-4999-8e8c-3bec71950d83" />

O sistema **KCALMA** foi desenvolvido utilizando uma arquitetura baseada em **MVC**

O **frontend** é responsável pela interface com o usuário e pela interação com o sistema através do navegador. Essa camada realiza requisições HTTP para o backend utilizando o padrão **REST**, enviando e recebendo dados por meio da API.

O **backend** foi desenvolvido utilizando **Java com Spring Boot** e está organizado em camadas que separam responsabilidades dentro da aplicação. A estrutura principal do backend é composta por:

- **Controllers**
- **Services**
- **Repositories**
- **Domain**

Os **controllers** expõem os endpoints da API REST e recebem as requisições do frontend.

Os **services** implementam a lógica de negócio da aplicação.

Os **repositories** são responsáveis pela comunicação com o banco de dados.

As classes do **domain** representam as entidades do sistema e são mapeadas para tabelas do banco de dados utilizando **JPA**.

Essa separação em camadas permite organizar melhor o código e manter responsabilidades bem definidas dentro do sistema.

---

# Projeto de Componentes

<img width="698" height="723" alt="Kcalma" src="https://github.com/user-attachments/assets/1f39f236-5180-4d89-9f85-20c422e27cc6" />

O sistema é dividido em componentes responsáveis por diferentes funcionalidades da aplicação. Esses componentes são organizados principalmente dentro das camadas de **controllers**, **services**, **repositories** e **domain**.

## Componente de Autenticação

O componente de autenticação é responsável por gerenciar o processo de cadastro e login de usuários.

Esse componente expõe endpoints através do `AuthController` e utiliza serviços responsáveis pela autenticação, geração de tokens e gerenciamento de tokens de atualização.

Exemplo de endpoint de autenticação:

```java
@PostMapping("/login")
public ResponseEntity<AuthResponseDTO> authenticate(@RequestBody LoginRequestDTO data) {
    User authenticatedUser = authenticationService.authenticate(data);

    String jwtToken = jwtService.generateToken(authenticatedUser);

    RefreshToken refreshToken = refreshTokenService.createRefreshToken(authenticatedUser.getId());

    return ResponseEntity.ok(new AuthResponseDTO(jwtToken, refreshToken.getToken()));
}
````

Nesse fluxo:

1. O controller recebe os dados de login.
2. O `AuthenticationService` realiza a autenticação do usuário.
3. O `JwtService` gera o token JWT.
4. O `RefreshTokenService` cria um refresh token.

---

## Componente de Serviços de Autenticação

A lógica de autenticação da aplicação está concentrada no `AuthenticationService`.

Essa classe é responsável por:

* registrar novos usuários
* autenticar usuários existentes

Exemplo do método responsável pelo cadastro de usuários:

```java
public void signup(RegisterRequestDTO input) {
    User newUser = new User();

    newUser.setPassword(passwordEncoder.encode(input.password()));
    newUser.setEmail(input.email());
    newUser.setName(input.name());
    newUser.setRole(input.role());

    if (input.altura() < 50 || input.altura() > 300)
        throw new IllegalArgumentException("Altura deve ser entre 50cm e 300cm");

    newUser.setAltura(input.altura());

    userRepository.save(newUser);
}
```

Esse método cria um novo usuário, realiza validações e salva os dados no banco de dados através do `UserRepository`.

---

## Componente de Persistência de Dados

A persistência de dados da aplicação é realizada utilizando **Spring Data JPA**, que permite mapear objetos do domínio para tabelas do banco de dados.

As entidades são anotadas com `@Entity` e mapeadas para tabelas através de anotações do JPA.

Exemplo da entidade `MealFoods`:

```java
@Entity
@Table(name = "meals_foods")
public class MealFoods {

    @EmbeddedId
    private MealFoodId id;

    @ManyToOne
    @MapsId("mealId")
    @JoinColumn(name = "meal_Id")
    private Meal meal;

    @ManyToOne
    @MapsId("foodId")
    @JoinColumn(name = "food_Id")
    private Food food;

    @Column(nullable = false)
    private double amount;

    @Transient
    private double calories;
}
```

Essa entidade representa a relação entre refeições (`Meal`) e alimentos (`Food`), permitindo associar vários alimentos a uma refeição e registrar a quantidade consumida.

---

# Propriedades e Princípios de Projeto

Durante o desenvolvimento do sistema foram aplicadas algumas propriedades e princípios de projeto para melhorar a organização e manutenção do código.

## Separação de Responsabilidades

O sistema foi estruturado em camadas para separar responsabilidades dentro da aplicação.

* **Controllers** lidam com requisições HTTP
* **Services** implementam a lógica de negócio
* **Repositories** realizam acesso ao banco de dados
* **Domain** representa as entidades do sistema

Exemplo no `AuthController`, onde o controller delega a autenticação para o serviço:

```java
@PostMapping("/login")
public ResponseEntity<AuthResponseDTO> authenticate(@RequestBody LoginRequestDTO data) {
    User authenticatedUser = authenticationService.authenticate(data);

    String jwtToken = jwtService.generateToken(authenticatedUser);

    RefreshToken refreshToken = refreshTokenService.createRefreshToken(authenticatedUser.getId());

    return ResponseEntity.ok(new AuthResponseDTO(jwtToken, refreshToken.getToken()));
}
```

Nesse caso o controller apenas coordena a requisição e delega a lógica de autenticação para os serviços responsáveis.

---

## Uso de Serviços para Lógica de Negócio

A lógica de negócio da aplicação é implementada em classes de serviço anotadas com `@Service`.

Exemplo da classe `AuthenticationService`:

```java
@Service
public class AuthenticationService {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;
    private final AuthenticationManager authenticationManager;

}
```

Essa classe encapsula funcionalidades relacionadas à autenticação e registro de usuários.

---

## Uso de Repositórios para Persistência

O acesso ao banco de dados é realizado através de repositórios, como o `UserRepository`.

Exemplo de uso do repositório:

```java
userRepository.save(newUser);
```

Esse padrão permite separar a lógica de persistência da lógica de negócio da aplicação.

---

## Uso de DTOs

O sistema utiliza **DTOs (Data Transfer Objects)** para transferir dados entre o cliente e o servidor.

Exemplo no endpoint de login:

```java
public ResponseEntity<AuthResponseDTO> authenticate(@RequestBody LoginRequestDTO data)
```

Nesse caso:

* `LoginRequestDTO` representa os dados recebidos na requisição
* `AuthResponseDTO` representa os dados enviados na resposta

O uso de DTOs evita que as entidades do domínio sejam expostas diretamente pela API.

---

## Validação de Dados

Algumas validações são realizadas na camada de serviço antes de persistir os dados.

Exemplo presente no cadastro de usuários:

```java
if (input.altura() < 50 || input.altura() > 300)
    throw new IllegalArgumentException("Altura deve ser entre 50cm e 300cm");
```

Essa validação garante que os dados armazenados no sistema estejam dentro de limites definidos pela aplicação.
