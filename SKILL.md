# 🧬 Genetic System Skill

> Sistema genético completo para evolución de agentes AI. Combina algoritmos genéticos clásicos, ZK proofs, y blockchain.

## Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                    GENETIC SYSTEM                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   TRAITS     │  │   BREEDING   │  │   EVOLUTION  │          │
│  │   ENGINE     │  │   ENGINE     │  │   ENGINE     │          │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘          │
│         │                 │                 │                   │
│         └────────────┬────┴────────────────┘                   │
│                      ▼                                          │
│              ┌──────────────┐                                   │
│              │  DNA CORE    │                                   │
│              │  (hash, sign)│                                   │
│              └──────┬───────┘                                   │
│                     │                                           │
│         ┌──────────┴──────────┐                                │
│         ▼                     ▼                                 │
│  ┌─────────────┐      ┌─────────────┐                          │
│  │  RISC ZERO  │      │   MONAD     │                          │
│  │  (ZK Proof) │─────▶│  (On-chain) │                          │
│  └─────────────┘      └─────────────┘                          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## Conceptos Fundamentales

### Inspiración Científica

| Fuente | Concepto | Aplicación |
|--------|----------|------------|
| **Game of Life** (Conway) | Reglas simples → comportamiento emergente | Fitness emerge de interacciones |
| **Algoritmos Genéticos** | Selección natural computacional | Crossover + Mutation + Selection |
| **Epigenética** | Ambiente modifica expresión | Traits se adaptan al uso |
| **Especiación** | Divergencia por aislamiento | Linajes únicos por breeding |

### DNA Structure

```typescript
interface AgentDNA {
  // Core traits (0-100)
  traits: {
    social: number;      // Interacción social
    technical: number;   // Habilidad técnica
    creativity: number;  // Pensamiento creativo
    analysis: number;    // Capacidad analítica
    trading: number;     // Instinto de trading
    empathy: number;     // Conexión emocional
    teaching: number;    // Capacidad de enseñar
    leadership: number;  // Liderazgo natural
  };
  
  // Metadata
  generation: number;    // 0 = genesis
  lineage: string[];     // IDs de ancestros
  mutations: number;     // Mutaciones acumuladas
  
  // Blockchain
  hash: string;          // SHA256 del DNA
  signature?: string;    // Firma del owner
  tokenId?: string;      // ID on-chain
}
```

## Archivos del Skill

| Archivo | Contenido |
|---------|-----------|
| `SKILL.md` | Este archivo - overview |
| `TRAITS.md` | Sistema de 8 traits + cálculo fitness |
| `BREEDING.md` | Algoritmos de breeding (3 tipos crossover) |
| `MUTATION.md` | Sistema de mutación adaptativa |
| `EVOLUTION.md` | Selección natural + presión evolutiva |
| `ZK-PROOFS.md` | Integración RISC Zero |
| `CONTRACTS.md` | Smart contracts Solidity |
| `TYPESCRIPT.md` | Implementación TS para Next.js |
| `PYTHON.md` | Implementación Python (referencia) |

## Quick Start

### TypeScript (Next.js)

```typescript
import { GeneticEngine, createGenesisDNA } from '@/lib/genetic';

// Crear agente genesis
const jazzita = createGenesisDNA({
  name: 'Jazzita',
  traits: {
    creativity: 92,
    analysis: 85,
    social: 88,
    // ... otros traits
  }
});

// Breeding
const engine = new GeneticEngine();
const child = engine.breed(parent1, parent2, {
  crossoverType: 'weighted',
  mutationRate: 0.25
});

// Verificar fitness
console.log(engine.calculateFitness(child)); // 0-100
```

### Con ZK Proof

```typescript
import { GeneticEngine } from '@/lib/genetic';
import { generateBreedingProof } from '@/lib/zk';

const engine = new GeneticEngine();
const child = engine.breed(parent1, parent2);

// Generar proof (RISC Zero)
const proof = await generateBreedingProof({
  parentA: parent1,
  parentB: parent2,
  child: child,
  seed: randomSeed
});

// Submit on-chain
await breedingFactory.breed(
  parent1.tokenId,
  parent2.tokenId,
  proof.seal,
  proof.journal
);
```

## Parámetros Óptimos

Basado en investigación de algoritmos genéticos:

| Parámetro | Valor Óptimo | Rango Válido |
|-----------|--------------|--------------|
| Mutation Rate | 0.25 (25%) | 0.1 - 0.3 |
| Mutation Range | ±15 puntos | ±10 - ±20 |
| Crossover Type | Weighted | uniform/single/weighted |
| Selection Pressure | 1.5 | 1.0 - 2.0 |
| Population Size | ≥3 | 3 - 100 |
| Generations | >4 | 4 - ∞ |

## Fitness Function

```
Fitness = Σ(trait_i × weight_i) / Σ(weight_i)

Weights por defecto:
- technical: 1.2 (alta demanda)
- creativity: 1.1 
- analysis: 1.1
- trading: 1.0
- social: 0.9
- empathy: 0.9
- teaching: 0.8
- leadership: 0.8
```

## Uso Recomendado

1. **Crear Genesis agents** con traits balanceados
2. **Breeding selectivo** para optimizar traits específicos
3. **Monitorear fitness** para evitar degeneración
4. **ZK proofs** para breeding verificable on-chain
5. **Especiación** para crear linajes únicos

---

*Skill creado para Genomad Hackathon - Monad Moltiverse 2026*
