# EC04 — API REST Symfony (pattern JWT_SETUP)

## Setup

```bash
symfony new ec04 --webapp
cd ec04
composer require lexik/jwt-authentication-bundle -W
php bin/console lexik:jwt:generate-keypair
composer require nelmio/api-doc-bundle nelmio/cors-bundle
composer require --dev symfony/test-pack
```

---

## Entités

```bash
php bin/console make:entity
# Créer : Formation / Competence / Inscription
php bin/console make:user
# Nom : User | stocker en BDD : yes | propriété unique : email | hacher mdp : yes
```

### Formation

```php
<?php
namespace App\Entity;

use App\Repository\FormationRepository;
use Doctrine\Common\Collections\ArrayCollection;
use Doctrine\Common\Collections\Collection;
use Doctrine\ORM\Mapping as ORM;
use Symfony\Component\Validator\Constraints as Assert;

#[ORM\Entity(repositoryClass: FormationRepository::class)]
class Formation
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $id = null;

    #[ORM\Column(length: 255)]
    #[Assert\NotBlank]
    private ?string $title = null;

    #[ORM\Column]
    #[Assert\Positive]
    private ?int $duration = null;

    #[ORM\Column(length: 50)]
    #[Assert\NotBlank]
    private ?string $level = null;

    // Côté PROPRIÉTAIRE du ManyToMany
    #[ORM\ManyToMany(targetEntity: Competence::class, inversedBy: 'formations')]
    #[ORM\JoinTable(name: 'formation_competence')]
    private Collection $competences;

    #[ORM\OneToMany(targetEntity: Inscription::class, mappedBy: 'formation', cascade: ['remove'])]
    private Collection $inscriptions;

    public function __construct()
    {
        $this->competences  = new ArrayCollection();
        $this->inscriptions = new ArrayCollection();
    }

    public function getId(): ?int { return $this->id; }
    public function getTitle(): ?string { return $this->title; }
    public function setTitle(string $t): static { $this->title = $t; return $this; }
    public function getDuration(): ?int { return $this->duration; }
    public function setDuration(int $d): static { $this->duration = $d; return $this; }
    public function getLevel(): ?string { return $this->level; }
    public function setLevel(?string $l): static { $this->level = $l; return $this; }
    public function getCompetences(): Collection { return $this->competences; }
    public function addCompetence(Competence $c): static
    {
        if (!$this->competences->contains($c)) $this->competences->add($c);
        return $this;
    }
    public function removeCompetence(Competence $c): static
    {
        $this->competences->removeElement($c);
        return $this;
    }
    public function getInscriptions(): Collection { return $this->inscriptions; }

    public function toArray(): array
    {
        return [
            'id'          => $this->id,
            'title'       => $this->title,
            'duration'    => $this->duration,
            'level'       => $this->level,
            'competences' => $this->competences->map(fn(Competence $c) => $c->toArray())->toArray(),
        ];
    }
}
```

### Competence

```php
<?php
namespace App\Entity;

use App\Repository\CompetenceRepository;
use Doctrine\Common\Collections\ArrayCollection;
use Doctrine\Common\Collections\Collection;
use Doctrine\ORM\Mapping as ORM;
use Symfony\Component\Validator\Constraints as Assert;

#[ORM\Entity(repositoryClass: CompetenceRepository::class)]
class Competence
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $id = null;

    #[ORM\Column(length: 100)]
    #[Assert\NotBlank]
    private ?string $name = null;

    // Côté INVERSE — pas de JoinTable ici
    #[ORM\ManyToMany(targetEntity: Formation::class, mappedBy: 'competences')]
    private Collection $formations;

    public function __construct()
    {
        $this->formations = new ArrayCollection();
    }

    public function getId(): ?int { return $this->id; }
    public function getName(): ?string { return $this->name; }
    public function setName(string $n): static { $this->name = $n; return $this; }
    public function getFormations(): Collection { return $this->formations; }

    public function toArray(): array
    {
        return [
            'id'   => $this->id,
            'name' => $this->name,
        ];
    }
}
```

### Inscription

```php
<?php
namespace App\Entity;

use App\Repository\InscriptionRepository;
use Doctrine\ORM\Mapping as ORM;
use Symfony\Bridge\Doctrine\Validator\Constraints\UniqueEntity;
use Symfony\Component\Validator\Constraints as Assert;

#[ORM\Entity(repositoryClass: InscriptionRepository::class)]
#[ORM\HasLifecycleCallbacks]
#[UniqueEntity(fields: ['username', 'formation'])]
class Inscription
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column]
    private ?int $id = null;

    #[ORM\Column(length: 100)]
    #[Assert\NotBlank]
    private ?string $username = null;

    #[ORM\Column(length: 180)]
    #[Assert\NotBlank]
    #[Assert\Email]
    private ?string $email = null;

    #[ORM\Column(type: 'datetime')]
    private ?\DateTimeInterface $createdAt = null;

    // Vraie relation vers Formation
    #[ORM\ManyToOne(targetEntity: Formation::class, inversedBy: 'inscriptions')]
    #[ORM\JoinColumn(nullable: false)]
    private ?Formation $formation = null;

    #[ORM\PrePersist]
    public function onPrePersist(): void
    {
        $this->createdAt = new \DateTime();
    }

    public function getId(): ?int { return $this->id; }
    public function getUsername(): ?string { return $this->username; }
    public function setUsername(string $u): static { $this->username = $u; return $this; }
    public function getEmail(): ?string { return $this->email; }
    public function setEmail(string $e): static { $this->email = $e; return $this; }
    public function getCreatedAt(): ?\DateTimeInterface { return $this->createdAt; }
    public function getFormation(): ?Formation { return $this->formation; }
    public function setFormation(Formation $f): static { $this->formation = $f; return $this; }

    public function toArray(): array
    {
        return [
            'id'          => $this->id,
            'username'    => $this->username,
            'email'       => $this->email,
            'createdAt'   => $this->createdAt?->format(\DateTimeInterface::ATOM),
            'formationId' => $this->formation?->getId(),
            'formation'   => $this->formation?->getTitle(),
        ];
    }
}
```

---

## BDD

```bash
php bin/console doctrine:database:create
php bin/console make:migration
php bin/console doctrine:migrations:migrate
```

---

## Controllers

```bash
php bin/console make:controller FormationController
php bin/console make:controller CompetenceController
php bin/console make:controller InscriptionController
php bin/console make:controller UserController
```

### UserController — register + login

```php
<?php
namespace App\Controller;

use App\Entity\User;
use Doctrine\ORM\EntityManagerInterface;
use Lexik\Bundle\JWTAuthenticationBundle\Services\JWTTokenManagerInterface;
use OpenApi\Attributes as OA;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\PasswordHasher\Hasher\UserPasswordHasherInterface;
use Symfony\Component\Routing\Attribute\Route;

final class UserController extends AbstractController
{
    #[Route('/user', methods: ['POST'])]
    #[OA\Post(path: '/user', summary: 'Créer un utilisateur', tags: ['Auth'])]
    public function register(Request $request, UserPasswordHasherInterface $hasher, EntityManagerInterface $em): Response
    {
        $data = json_decode($request->getContent(), true);
        $user = new User();
        $user->setEmail($data['email']);
        $user->setPassword($hasher->hashPassword($user, $data['password']));
        $em->persist($user);
        $em->flush();
        return $this->json(['message' => 'User created', 'id' => $user->getId()]);
    }

    #[Route('/login', methods: ['POST'])]
    #[OA\Post(path: '/login', summary: 'Login → token JWT', tags: ['Auth'])]
    public function login(Request $request, UserPasswordHasherInterface $hasher, EntityManagerInterface $em, JWTTokenManagerInterface $jwt): Response
    {
        $data = json_decode($request->getContent(), true);
        $user = $em->getRepository(User::class)->findOneBy(['email' => $data['email']]);
        if (!$user || !$hasher->isPasswordValid($user, $data['password'])) {
            return $this->json(['message' => 'Invalid credentials'], 401);
        }
        return $this->json(['token' => $jwt->create($user)]);
    }
}
```

### Pattern controller métier — FormationController

```php
<?php
namespace App\Controller;

use App\Entity\Formation;
use App\Repository\FormationRepository;
use Doctrine\ORM\EntityManagerInterface;
use OpenApi\Attributes as OA;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;
use Symfony\Component\Validator\Validator\ValidatorInterface;

#[Route('/formations')]
final class FormationController extends AbstractController
{
    #[Route('', methods: ['GET'])]
    #[OA\Get(path: '/formations', summary: 'Liste des formations', tags: ['Formations'],
        responses: [new OA\Response(response: 200, description: 'OK')]
    )]
    public function index(FormationRepository $repo): JsonResponse
    {
        return $this->json(array_map(fn($f) => $f->toArray(), $repo->findAll()));
    }

    #[Route('/{id}', methods: ['GET'])]
    #[OA\Get(path: '/formations/{id}', summary: 'Détail formation', tags: ['Formations'],
        parameters: [new OA\Parameter(name: 'id', in: 'path', required: true, schema: new OA\Schema(type: 'integer'))],
        responses: [new OA\Response(response: 200, description: 'OK'), new OA\Response(response: 404, description: 'Not found')]
    )]
    public function show(int $id, FormationRepository $repo): JsonResponse
    {
        $f = $repo->find($id);
        if (!$f) return $this->json(['error' => 'Not found.'], 404);
        return $this->json($f->toArray());
    }

    #[Route('', methods: ['POST'])]
    #[OA\Post(path: '/formations', summary: 'Créer une formation', tags: ['Formations'],
        responses: [new OA\Response(response: 201, description: 'Créé'), new OA\Response(response: 400, description: 'Erreur')]
    )]
    public function new(Request $request, EntityManagerInterface $em, ValidatorInterface $validator): JsonResponse
    {
        $data = json_decode($request->getContent(), true);
        if (!is_array($data)) return $this->json(['error' => 'JSON invalide.'], 400);

        $f = new Formation();
        if (isset($data['title']))    $f->setTitle($data['title']);
        if (isset($data['duration'])) $f->setDuration((int) $data['duration']);
        if (isset($data['level']))    $f->setLevel($data['level']);

        $errors = $validator->validate($f);
        if (count($errors) > 0) return $this->json(['error' => $errors[0]->getMessage()], 400);

        $em->persist($f);
        $em->flush();
        return $this->json($f->toArray(), 201);
    }

    #[Route('/{id}', methods: ['PATCH'])]
    #[OA\Patch(path: '/formations/{id}', summary: 'Modifier une formation', tags: ['Formations'],
        parameters: [new OA\Parameter(name: 'id', in: 'path', required: true, schema: new OA\Schema(type: 'integer'))],
        responses: [new OA\Response(response: 200, description: 'OK'), new OA\Response(response: 404, description: 'Not found')]
    )]
    public function edit(int $id, Request $request, FormationRepository $repo, EntityManagerInterface $em, ValidatorInterface $validator): JsonResponse
    {
        $f = $repo->find($id);
        if (!$f) return $this->json(['error' => 'Not found.'], 404);

        $data = json_decode($request->getContent(), true);
        if (array_key_exists('title', $data))    $f->setTitle($data['title']);
        if (array_key_exists('duration', $data)) $f->setDuration((int) $data['duration']);
        if (array_key_exists('level', $data))    $f->setLevel($data['level']);

        $errors = $validator->validate($f);
        if (count($errors) > 0) return $this->json(['error' => $errors[0]->getMessage()], 400);

        $em->flush();
        return $this->json($f->toArray());
    }

    #[Route('/{id}', methods: ['DELETE'])]
    #[OA\Delete(path: '/formations/{id}', summary: 'Supprimer une formation', tags: ['Formations'],
        parameters: [new OA\Parameter(name: 'id', in: 'path', required: true, schema: new OA\Schema(type: 'integer'))],
        responses: [new OA\Response(response: 204, description: 'Supprimé'), new OA\Response(response: 404, description: 'Not found')]
    )]
    public function delete(int $id, FormationRepository $repo, EntityManagerInterface $em): Response
    {
        $f = $repo->find($id);
        if (!$f) return $this->json(['error' => 'Not found.'], 404);
        $em->remove($f);
        $em->flush();
        return new JsonResponse(null, 204);
    }
}
```

> Fais pareil pour CompetenceController (champ : `name`) et InscriptionController (route `/formations/{id}/inscriptions`, GET liste + POST créer, pas de PATCH/DELETE).

### InscriptionController

```php
#[Route('/formations/{id}/inscriptions')]
final class InscriptionController extends AbstractController
{
    #[Route('', methods: ['GET'])]
    public function index(int $id, FormationRepository $formationRepo, InscriptionRepository $repo): JsonResponse
    {
        $f = $formationRepo->find($id);
        if (!$f) return $this->json(['error' => 'Not found.'], 404);
        return $this->json(array_map(fn($i) => $i->toArray(), $repo->findBy(['formation' => $f])));
    }

    #[Route('', methods: ['POST'])]
    public function new(int $id, Request $request, FormationRepository $formationRepo, EntityManagerInterface $em, ValidatorInterface $validator): JsonResponse
    {
        $f = $formationRepo->find($id);
        if (!$f) return $this->json(['error' => 'Not found.'], 404);

        $data = json_decode($request->getContent(), true);
        $i = new Inscription();
        if (isset($data['username'])) $i->setUsername($data['username']);
        if (isset($data['email']))    $i->setEmail($data['email']);
        $i->setFormation($f);

        $errors = $validator->validate($i);
        if (count($errors) > 0) return $this->json(['error' => $errors[0]->getMessage()], 400);

        $em->persist($i);
        $em->flush();
        return $this->json($i->toArray(), 201);
    }
}
```

---

## JWT — security.yaml

`config/packages/security.yaml` :

```yaml
security:
    password_hashers:
        Symfony\Component\Security\Core\User\PasswordAuthenticatedUserInterface: 'auto'

    providers:
        app_user_provider:
            entity:
                class: App\Entity\User
                property: email

    firewalls:
        dev:
            pattern: ^/(_profiler|_wdt|assets|build)/
            security: false
        main:
            lazy: true
            provider: app_user_provider
            jwt: ~

    access_control:
        - { path: ^/formations, roles: IS_AUTHENTICATED_FULLY }
        - { path: ^/competences, roles: IS_AUTHENTICATED_FULLY }
```

`config/packages/lexik_jwt_authentication.yaml` :

```yaml
lexik_jwt_authentication:
    secret_key: '%env(resolve:JWT_SECRET_KEY)%'
    public_key: '%env(resolve:JWT_PUBLIC_KEY)%'
    pass_phrase: '%env(JWT_PASSPHRASE)%'
```

**Tester dans Postman :**
```
POST /user  →  { "email": "test@test.com", "password": "password123" }
POST /login →  { "email": "test@test.com", "password": "password123" }
             ← { "token": "eyJ..." }
```
Ensuite : `Authorization: Bearer TOKEN` sur les routes protégées.

---

## Swagger

`config/packages/nelmio_api_doc.yaml` :

```yaml
nelmio_api_doc:
    documentation:
        info:
            title: SkillHub API
            version: 1.0.0
        components:
            securitySchemes:
                Bearer:
                    type: http
                    scheme: bearer
                    bearerFormat: JWT
        security:
            - Bearer: []
    areas:
        path_patterns:
            - ^/(?!_)
```

`config/routes/nelmio_api_doc.yaml` :

```yaml
app.swagger_ui:
    path: /api/doc
    methods: GET
    defaults:
        _controller: nelmio_api_doc.controller.swagger_ui
```

→ `http://localhost:8000/api/doc`

---

## Tests

### tests/ApiTestCase.php — copier tel quel

```php
<?php
namespace App\Tests;

use Doctrine\ORM\EntityManagerInterface;
use Doctrine\ORM\Tools\SchemaTool;
use Symfony\Bundle\FrameworkBundle\KernelBrowser;
use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;

abstract class ApiTestCase extends WebTestCase
{
    protected KernelBrowser $client;
    protected EntityManagerInterface $em;

    protected function setUp(): void
    {
        $this->client = static::createClient();
        $this->em     = static::getContainer()->get(EntityManagerInterface::class);

        $tool    = new SchemaTool($this->em);
        $classes = $this->em->getMetadataFactory()->getAllMetadata();
        $tool->dropSchema($classes);
        $tool->createSchema($classes);
    }

    protected function tearDown(): void { parent::tearDown(); }

    protected function getToken(string $email = 'test@example.com', string $password = 'password123'): string
    {
        $this->json('POST', '/user', ['email' => $email, 'password' => $password]);
        $this->json('POST', '/login', ['email' => $email, 'password' => $password]);
        return json_decode($this->client->getResponse()->getContent(), true)['token'];
    }

    protected function json(string $method, string $url, array $body = []): void
    {
        $this->client->request($method, $url, [], [], ['CONTENT_TYPE' => 'application/json'], $body ? json_encode($body) : null);
    }

    protected function authJson(string $method, string $url, string $token, array $body = []): void
    {
        $this->client->request($method, $url, [], [], [
            'CONTENT_TYPE'       => 'application/json',
            'HTTP_AUTHORIZATION' => 'Bearer ' . $token,
        ], $body ? json_encode($body) : null);
    }

    protected function responseData(): array
    {
        return json_decode($this->client->getResponse()->getContent(), true) ?? [];
    }
}
```

### tests/Controller/FormationControllerTest.php

```php
<?php
namespace App\Tests\Controller;

use App\Tests\ApiTestCase;

class FormationControllerTest extends ApiTestCase
{
    public function testGetAllFormationsReturns200(): void
    {
        $token = $this->getToken();
        $this->authJson('GET', '/formations', $token);
        $this->assertResponseStatusCodeSame(200);
    }

    public function testGetUnknownFormationReturns404(): void
    {
        $token = $this->getToken();
        $this->authJson('GET', '/formations/99999', $token);
        $this->assertResponseStatusCodeSame(404);
    }

    public function testCreateFormationReturns201(): void
    {
        $token = $this->getToken();
        $this->authJson('POST', '/formations', $token, [
            'title' => 'Formation Test', 'duration' => 10, 'level' => 'beginner'
        ]);
        $this->assertResponseStatusCodeSame(201);
        $this->assertArrayHasKey('id', $this->responseData());
    }

    public function testCreateFormationWithoutTokenReturns401(): void
    {
        $this->json('POST', '/formations', ['title' => 'Test', 'duration' => 5, 'level' => 'beginner']);
        $this->assertResponseStatusCodeSame(401);
    }

    public function testCreateFormationValidationErrorReturns400(): void
    {
        $token = $this->getToken();
        $this->authJson('POST', '/formations', $token, ['duration' => 5]);
        $this->assertResponseStatusCodeSame(400);
    }
}
```

```bash
php bin/phpunit
```

---

## Codes HTTP

| 200 | GET / PATCH ok |
| 201 | POST ok |
| 204 | DELETE ok |
| 400 | Validation échouée |
| 401 | Pas de token |
| 404 | Introuvable |
