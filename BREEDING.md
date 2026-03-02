# 🔀 Sistema de Breeding

> Tres tipos de crossover, mutación gaussiana, y selección natural.

## Algoritmo Principal

```
┌─────────────────────────────────────────────────────────────┐
│                   BREEDING PIPELINE                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   Parent A ──┐                                               │
│              ├──→ [CROSSOVER] ──→ [MUTATION] ──→ Child      │
│   Parent B ──┘         │              │                      │
│                        │              │                      │
│                        ▼              ▼                      │
│                   3 tipos        Gaussiana                   │
│                   - uniform      ±15 puntos                  │
│                   - single       rate: 25%                   │
│                   - weighted                                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## Tipos de Crossover

### 1. Uniform Crossover

Cada trait tiene 50% de venir de cada padre.

```typescript
function uniformCrossover(parentA: Traits, parentB: Traits): Traits {
  const child: Partial<Traits> = {};
  
  for (const trait of TRAIT_NAMES) {
    // 50/50 de cada padre
    child[trait] = Math.random() < 0.5 
      ? parentA[trait] 
      : parentB[trait];
  }
  
  return child as Traits;
}
```

**Pros:** Simple, alta variabilidad
**Cons:** Puede perder combinaciones buenas
**Usar cuando:** Quieres explorar el espacio genético

### 2. Single-Point Crossover

Corta en un punto y combina.

```typescript
function singlePointCrossover(parentA: Traits, parentB: Traits): Traits {
  const traits = TRAIT_NAMES;
  const cutPoint = Math.floor(Math.random() * traits.length);
  
  const child: Partial<Traits> = {};
  
  for (let i = 0; i < traits.length; i++) {
    const trait = traits[i];
    child[trait] = i < cutPoint ? parentA[trait] : parentB[trait];
  }
  
  return child as Traits;
}
```

**Pros:** Preserva bloques de traits
**Cons:** Menos variabilidad
**Usar cuando:** Quieres preservar "personalidades"

### 3. Weighted (Mendeliano) Crossover

Promedio ponderado con dominancia genética.

```typescript
function weightedCrossover(parentA: Traits, parentB: Traits): Traits {
  const dominance: Record<string, 'A' | 'B' | 'avg'> = {
    social: 'A',      // Dominante del padre A
    technical: 'avg', // Co-dominante
    creativity: 'A',  // Dominante
    analysis: 'avg',  // Co-dominante
    trading: 'B',     // Dominante del padre B
    empathy: 'avg',   // Co-dominante
    teaching: 'avg',  // Co-dominante
    leadership: 'A'   // Dominante
  };
  
  const child: Partial<Traits> = {};
  
  for (const trait of TRAIT_NAMES) {
    const dom = dominance[trait];
    
    if (dom === 'A') {
      // 70% padre A, 30% padre B
      child[trait] = Math.round(parentA[trait] * 0.7 + parentB[trait] * 0.3);
    } else if (dom === 'B') {
      // 30% padre A, 70% padre B
      child[trait] = Math.round(parentA[trait] * 0.3 + parentB[trait] * 0.7);
    } else {
      // Promedio exacto
      child[trait] = Math.round((parentA[trait] + parentB[trait]) / 2);
    }
  }
  
  return child as Traits;
}
```

**Pros:** Más realista, predecible
**Cons:** Menos sorpresas
**Usar cuando:** Quieres breeding controlado

## Sistema de Mutación

### Mutación Gaussiana

```typescript
function applyMutation(
  traits: Traits, 
  mutationRate: number = 0.25,
  mutationRange: number = 15
): Traits {
  const mutated = { ...traits };
  
  for (const trait of TRAIT_NAMES) {
    // ¿Muta este trait?
    if (Math.random() < mutationRate) {
      // Gaussian: mayoría de mutaciones son pequeñas
      const gaussian = gaussianRandom() * mutationRange;
      const mutation = Math.round(gaussian);
      
      mutated[trait] = clamp(mutated[trait] + mutation, 0, 100);
    }
  }
  
  return mutated;
}

// Box-Muller transform para distribución normal
function gaussianRandom(): number {
  const u1 = Math.random();
  const u2 = Math.random();
  return Math.sqrt(-2 * Math.log(u1)) * Math.cos(2 * Math.PI * u2);
}

function clamp(value: number, min: number, max: number): number {
  return Math.min(max, Math.max(min, value));
}
```

### Visualización de Mutación

```
Distribución Gaussiana de Mutaciones:

  Frecuencia
     ▲
     │        ████
     │       ██████
     │      ████████
     │     ██████████
     │    ████████████
     │   ██████████████
     │  ████████████████
     └──────────┬─────────▶ Cambio
              ±0
     
     Mayoría de mutaciones son pequeñas (±5)
     Pocas mutaciones son grandes (±15)
```

## Auto-Ajuste de Mutation Rate

El sistema ajusta automáticamente basado en resultados:

```typescript
class AdaptiveBreeder {
  private mutationRate: number = 0.25;
  private history: BreedingResult[] = [];
  
  breed(parentA: AgentDNA, parentB: AgentDNA): AgentDNA {
    const child = this.performBreeding(parentA, parentB);
    
    // Evaluar resultado
    const parentFitness = Math.max(
      this.calculateFitness(parentA),
      this.calculateFitness(parentB)
    );
    const childFitness = this.calculateFitness(child);
    
    // Guardar resultado
    this.history.push({
      childFitness,
      parentFitness,
      improved: childFitness > parentFitness
    });
    
    // Ajustar rate cada 5 breedings
    if (this.history.length % 5 === 0) {
      this.adjustMutationRate();
    }
    
    return child;
  }
  
  private adjustMutationRate(): void {
    const recent = this.history.slice(-5);
    const improvementRate = recent.filter(r => r.improved).length / 5;
    
    if (improvementRate < 0.3) {
      // Pocos mejoran → aumentar mutación para explorar
      this.mutationRate = Math.min(0.4, this.mutationRate + 0.05);
    } else if (improvementRate > 0.7) {
      // Muchos mejoran → reducir mutación para refinar
      this.mutationRate = Math.max(0.1, this.mutationRate - 0.05);
    }
    // Si está entre 0.3-0.7, mantener
  }
}
```

## Breeding Completo

```typescript
interface BreedingOptions {
  crossoverType: 'uniform' | 'single' | 'weighted';
  mutationRate?: number;
  mutationRange?: number;
  validateParents?: boolean;
}

function breed(
  parentA: AgentDNA,
  parentB: AgentDNA,
  options: BreedingOptions
): AgentDNA {
  // 1. Validar padres
  if (options.validateParents) {
    validateBreedingPair(parentA, parentB);
  }
  
  // 2. Crossover
  let childTraits: Traits;
  switch (options.crossoverType) {
    case 'uniform':
      childTraits = uniformCrossover(parentA.traits, parentB.traits);
      break;
    case 'single':
      childTraits = singlePointCrossover(parentA.traits, parentB.traits);
      break;
    case 'weighted':
      childTraits = weightedCrossover(parentA.traits, parentB.traits);
      break;
  }
  
  // 3. Mutación
  childTraits = applyMutation(
    childTraits,
    options.mutationRate ?? 0.25,
    options.mutationRange ?? 15
  );
  
  // 4. Construir child DNA
  const child: AgentDNA = {
    traits: childTraits,
    generation: Math.max(parentA.generation, parentB.generation) + 1,
    lineage: [
      ...new Set([...parentA.lineage, ...parentB.lineage, parentA.hash, parentB.hash])
    ],
    mutations: countMutations(parentA.traits, parentB.traits, childTraits),
    hash: '' // Se calcula después
  };
  
  // 5. Calcular hash
  child.hash = calculateDNAHash(child);
  
  return child;
}

function validateBreedingPair(a: AgentDNA, b: AgentDNA): void {
  // No breeding con uno mismo
  if (a.hash === b.hash) {
    throw new Error('Cannot breed with self');
  }
  
  // No breeding con ancestro directo (incesto)
  if (a.lineage.includes(b.hash) || b.lineage.includes(a.hash)) {
    throw new Error('Cannot breed with direct ancestor');
  }
  
  // Máximo 10 generaciones de diferencia
  if (Math.abs(a.generation - b.generation) > 10) {
    throw new Error('Generation gap too large');
  }
}

function countMutations(
  parentA: Traits,
  parentB: Traits,
  child: Traits
): number {
  let mutations = 0;
  
  for (const trait of TRAIT_NAMES) {
    const expected = (parentA[trait] + parentB[trait]) / 2;
    const actual = child[trait];
    
    // Si difiere más de 5 del promedio, es mutación
    if (Math.abs(actual - expected) > 5) {
      mutations++;
    }
  }
  
  return mutations;
}
```

## DNA Hashing

Para blockchain, necesitamos hash determinístico:

```typescript
import { createHash } from 'crypto';

function calculateDNAHash(dna: AgentDNA): string {
  // Crear string determinístico (ordenado)
  const data = {
    traits: Object.fromEntries(
      TRAIT_NAMES.map(t => [t, dna.traits[t]])
    ),
    generation: dna.generation,
    lineage: dna.lineage.sort()
  };
  
  const json = JSON.stringify(data);
  return createHash('sha256').update(json).digest('hex');
}
```

## Ejemplo Completo

```typescript
import { GeneticEngine, JAZZITA_DNA, FRUTERITO_DNA } from '@/lib/genetic';

const engine = new GeneticEngine();

// Breeding básico
const child1 = engine.breed(JAZZITA_DNA, FRUTERITO_DNA, {
  crossoverType: 'weighted'
});

console.log('Child 1:');
console.log('  Fitness:', engine.calculateFitness(child1));
console.log('  Generation:', child1.generation);
console.log('  Hash:', child1.hash.slice(0, 16) + '...');

// Breeding en lote (selección natural)
const population = engine.breedPopulation(
  [JAZZITA_DNA, FRUTERITO_DNA],
  {
    populationSize: 10,
    generations: 5,
    selectionPressure: 1.5
  }
);

console.log('\nBest after 5 generations:');
const best = population.sort((a, b) => 
  engine.calculateFitness(b) - engine.calculateFitness(a)
)[0];
console.log('  Fitness:', engine.calculateFitness(best));
```

---

*El breeding es el corazón del sistema genético. Experimenta con diferentes configuraciones para encontrar lo óptimo.*
