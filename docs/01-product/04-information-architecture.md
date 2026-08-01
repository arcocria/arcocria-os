# Information Architecture

## Estrutura principal

```text
Organização
├── Usuários internos
├── Marcas
│   ├── Usuários externos
│   ├── Playbook
│   ├── Planejamentos
│   ├── Projetos
│   ├── Campanhas
│   ├── Entregas
│   ├── Biblioteca
│   ├── Calendário
│   └── Histórico
└── Configurações
```

## Relações consolidadas

- Uma marca pertence a uma organização.
- Um projeto pertence a uma marca.
- Uma campanha pertence a uma marca e pode, opcionalmente, estar vinculada a um projeto.
- Uma entrega pertence a uma marca.
- Projeto e campanha são vínculos opcionais e independentes para a entrega.
- Uma entrega nunca pertence a dois projetos.
- Um arquivo pertence à marca e pode se relacionar a entrega, projeto, campanha, reunião ou biblioteca.
- Comentários pertencem a entregas no MVP.
- Toda ação relevante gera histórico.

## Organização atual

No MVP haverá uma organização: Arcocria.

A modelagem pode manter `organization_id`, sem implementar multi-organização completa.
