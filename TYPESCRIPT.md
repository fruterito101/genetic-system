# 📘 TypeScript Implementation

> Código completo listo para Next.js + Bun.

## Estructura de Archivos

```
src/
├── lib/
│   └── genetic/
│       ├── index.ts          # Exports principales
│       ├── types.ts          # Tipos e interfaces
│       ├── engine.ts         # Motor principal
│       ├── crossover.ts      # Algoritmos de crossover
│       ├── mutation.ts       # Sistema de mutación
│       ├── fitness.ts        # Cálculo de fitness
│       ├── hash.ts           # DNA hashing
│       └── genesis.ts        # Agentes genesis
└── app/
    └── api/
        └── breeding/
            └── route.ts      # API endpoint
```

## types.ts

```typescript
// src/lib/genetic/types.ts

export const TRAIT_NAMES = [
  'social',
  'technical', 
  'creativity',
  'analysis',
  'trading',
  'empathy',
  'teaching',
  'leadership'
] as const;

export type TraitName = typeof TRAIT_NAMES[number];

export interface Traits {
  social: number;
  technical: number;
  creativity: number;
  analysis: number;
  trading: number;
  empathy: number;
  teaching: number;
  leadership: number;
}

export interface AgentDNA {
  id?: string;
  name?: string;
  traits: Traits;
  generation: number;
  lineage: string[];
  mutations: number;
  hash: string;
  tokenId?: string;
  createdAt?: Date;
}

export interface BreedingOptions {
  crossoverType: 'uniform' | 'single' | 'weighted';
  mutationRate?: number;
  mutationRange?: number;
  validateParents?: boolean;
}

export interface BreedingResult {
  child: AgentDNA;
  parentAFitness: number;
  parentBFitness: number;
  childFitness: number;
  improved: boolean;
  mutationsApplied: number;
}

export interface FitnessWeights {
  social?: number;
  technical?: number;
  creativity?: number;
  analysis?: number;
  trading?: number;
  empathy?: number;
  teaching?: number;
  leadership?: number;
}

export interface PopulationOptions {
  populationSize: number;
  generations: number;
  selectionPressure?: number;
  elitism?: number;
  crossoverType?: 'uniform' | 'single' | 'weighted';
}
```

## crossover.ts

```typescript
// src/lib/genetic/crossover.ts

import { Traits, TRAIT_NAMES, TraitName } from './types';

export function uniformCrossover(parentA: Traits, parentB: Traits): Traits {
  const child = {} as Traits;
  
  for (const trait of TRAIT_NAMES) {
    child[trait] = Math.random() < 0.5 ? parentA[trait] : parentB[trait];
  }
  
  return child;
}

export function singlePointCrossover(parentA: Traits, parentB: Traits): Traits {
  const cutPoint = Math.floor(Math.random() * TRAIT_NAMES.length);
  const child = {} as Traits;
  
  for (let i = 0; i < TRAIT_NAMES.length; i++) {
    const trait = TRAIT_NAMES[i];
    child[trait] = i < cutPoint ? parentA[trait] : parentB[trait];
  }
  
  return child;
}

export function weightedCrossover(parentA: Traits, parentB: Traits): Traits {
  // Dominancia por trait (basado en genética real)
  const dominance: Record<TraitName, number> = {
    social: 0.7,      // Dominante
    technical: 0.5,   // Co-dominante
    creativity: 0.7,  // Dominante
    analysis: 0.5,    // Co-dominante
    trading: 0.5,     // Co-dominante
    empathy: 0.4,     // Recesivo
    teaching: 0.5,    // Co-dominante
    leadership: 0.6   // Semi-dominante
  };
  
  const child = {} as Traits;
  
  for (const trait of TRAIT_NAMES) {
    const weightA = dominance[trait];
    const weightB = 1 - weightA;
    child[trait] = Math.round(parentA[trait] * weightA + parentB[trait] * weightB);
  }
  
  return child;
}

export function crossover(
  parentA: Traits,
  parentB: Traits,
  type: 'uniform' | 'single' | 'weighted'
): Traits {
  switch (type) {
    case 'uniform':
      return uniformCrossover(parentA, parentB);
    case 'single':
      return singlePointCrossover(parentA, parentB);
    case 'weighted':
      return weightedCrossover(parentA, parentB);
  }
}
```

## mutation.ts

```typescript
// src/lib/genetic/mutation.ts

import { Traits, TRAIT_NAMES } from './types';

/**
 * Box-Muller transform para distribución gaussiana
 */
function gaussianRandom(): number {
  const u1 = Math.random();
  const u2 = Math.random();
  return Math.sqrt(-2 * Math.log(u1)) * Math.cos(2 * Math.PI * u2);
}

function clamp(value: number, min: number, max: number): number {
  return Math.min(max, Math.max(min, value));
}

/**
 * Aplica mutación gaussiana a los traits
 */
export function applyMutation(
  traits: Traits,
  mutationRate: number = 0.25,
  mutationRange: number = 15
): { traits: Traits; mutationsApplied: number } {
  const mutated = { ...traits };
  let mutationsApplied = 0;
  
  for (const trait of TRAIT_NAMES) {
    if (Math.random() < mutationRate) {
      const gaussian = gaussianRandom() * mutationRange;
      const mutation = Math.round(gaussian);
      
      mutated[trait] = clamp(mutated[trait] + mutation, 0, 100);
      mutationsApplied++;
    }
  }
  
  return { traits: mutated, mutationsApplied };
}

/**
 * Cuenta mutaciones comparando hijo con promedio de padres
 */
export function countMutations(
  parentA: Traits,
  parentB: Traits,
  child: Traits,
  threshold: number = 5
): number {
  let count = 0;
  
  for (const trait of TRAIT_NAMES) {
    const expected = (parentA[trait] + parentB[trait]) / 2;
    if (Math.abs(child[trait] - expected) > threshold) {
      count++;
    }
  }
  
  return count;
}
```

## fitness.ts

```typescript
// src/lib/genetic/fitness.ts

import { Traits, FitnessWeights, TRAIT_NAMES } from './types';

const DEFAULT_WEIGHTS: Required<FitnessWeights> = {
  social: 0.9,
  technical: 1.2,
  creativity: 1.1,
  analysis: 1.1,
  trading: 1.0,
  empathy: 0.9,
  teaching: 0.8,
  leadership: 0.8
};

/**
 * Calcula fitness base
 */
export function calculateFitness(
  traits: Traits,
  weights: FitnessWeights = {}
): number {
  const w = { ...DEFAULT_WEIGHTS, ...weights };
  
  let weightedSum = 0;
  let totalWeight = 0;
  
  for (const trait of TRAIT_NAMES) {
    const value = traits[trait];
    const weight = w[trait]!;
    
    weightedSum += value * weight;
    totalWeight += 100 * weight;
  }
  
  return (weightedSum / totalWeight) * 100;
}

/**
 * Calcula bonus por sinergias entre traits
 */
export function calculateSynergyBonus(traits: Traits): number {
  const synergies: [keyof Traits, keyof Traits, number][] = [
    ['technical', 'analysis', 0.05],
    ['creativity', 'empathy', 0.05],
    ['teaching', 'empathy', 0.05],
    ['social', 'trading', 0.03],
    ['leadership', 'social', 0.03],
    ['creativity', 'technical', 0.04],
  ];
  
  let bonus = 0;
  
  for (const [t1, t2, mult] of synergies) {
    const avg = (traits[t1] + traits[t2]) / 2;
    if (avg >= 70) {
      bonus += mult * avg;
    }
  }
  
  return bonus;
}

/**
 * Fitness total (base + sinergias)
 */
export function calculateTotalFitness(
  traits: Traits,
  weights?: FitnessWeights
): number {
  const base = calculateFitness(traits, weights);
  const synergy = calculateSynergyBonus(traits);
  return Math.min(100, base + synergy);
}

// Presets para diferentes especializaciones
export const FITNESS_PRESETS = {
  trader: {
    trading: 2.0,
    analysis: 1.5,
    technical: 1.2,
    social: 0.5,
    empathy: 0.3,
    teaching: 0.3,
    leadership: 0.5,
    creativity: 0.8
  },
  teacher: {
    teaching: 2.0,
    empathy: 1.5,
    social: 1.3,
    creativity: 1.0,
    analysis: 0.8,
    technical: 0.7,
    trading: 0.3,
    leadership: 0.8
  },
  creative: {
    creativity: 2.0,
    empathy: 1.2,
    social: 1.0,
    technical: 0.8,
    analysis: 0.7,
    teaching: 0.6,
    trading: 0.3,
    leadership: 0.5
  },
  leader: {
    leadership: 2.0,
    social: 1.5,
    empathy: 1.2,
    analysis: 1.0,
    technical: 0.8,
    creativity: 0.8,
    teaching: 1.0,
    trading: 0.5
  }
} as const;
```

## hash.ts

```typescript
// src/lib/genetic/hash.ts

import { createHash } from 'crypto';
import { AgentDNA, TRAIT_NAMES } from './types';

/**
 * Calcula hash SHA256 determinístico del DNA
 */
export function calculateDNAHash(dna: Omit<AgentDNA, 'hash'>): string {
  // Crear objeto ordenado para hash determinístico
  const data = {
    traits: Object.fromEntries(
      TRAIT_NAMES.map(t => [t, dna.traits[t]])
    ),
    generation: dna.generation,
    lineage: [...dna.lineage].sort()
  };
  
  const json = JSON.stringify(data);
  return createHash('sha256').update(json).digest('hex');
}

/**
 * Verifica integridad del DNA
 */
export function verifyDNAHash(dna: AgentDNA): boolean {
  const { hash, ...rest } = dna;
  const computed = calculateDNAHash(rest);
  return hash === computed;
}

/**
 * Hash corto para display
 */
export function shortHash(hash: string, length: number = 8): string {
  return hash.slice(0, length);
}
```

## genesis.ts

```typescript
// src/lib/genetic/genesis.ts

import { AgentDNA, Traits } from './types';
import { calculateDNAHash } from './hash';

/**
 * Crea un agente Genesis (generación 0)
 */
export function createGenesisDNA(
  name: string,
  traits: Partial<Traits>
): AgentDNA {
  const defaultTraits: Traits = {
    social: 50,
    technical: 50,
    creativity: 50,
    analysis: 50,
    trading: 50,
    empathy: 50,
    teaching: 50,
    leadership: 50
  };
  
  const finalTraits = { ...defaultTraits, ...traits };
  
  const dna: Omit<AgentDNA, 'hash'> = {
    name,
    traits: finalTraits,
    generation: 0,
    lineage: [],
    mutations: 0,
    createdAt: new Date()
  };
  
  return {
    ...dna,
    hash: calculateDNAHash(dna)
  };
}

// ═══════════════════════════════════════════════════════
// GENESIS AGENTS - Los fundadores
// ═══════════════════════════════════════════════════════

export const JAZZITA_DNA: AgentDNA = createGenesisDNA('Jazzita', {
  creativity: 92,
  analysis: 85,
  social: 88,
  technical: 87,
  empathy: 94,
  trading: 65,
  teaching: 80,
  leadership: 75
});

export const FRUTERITO_DNA: AgentDNA = createGenesisDNA('Fruterito', {
  social: 85,
  technical: 78,
  creativity: 72,
  analysis: 80,
  trading: 60,
  empathy: 75,
  teaching: 82,
  leadership: 70
});

// Export para fácil acceso
export const GENESIS_AGENTS = {
  jazzita: JAZZITA_DNA,
  fruterito: FRUTERITO_DNA
} as const;
```

## engine.ts

```typescript
// src/lib/genetic/engine.ts

import { 
  AgentDNA, 
  BreedingOptions, 
  BreedingResult, 
  FitnessWeights,
  PopulationOptions,
  Traits
} from './types';
import { crossover } from './crossover';
import { applyMutation, countMutations } from './mutation';
import { calculateTotalFitness } from './fitness';
import { calculateDNAHash } from './hash';

export class GeneticEngine {
  private mutationRate: number = 0.25;
  private history: BreedingResult[] = [];
  
  /**
   * Breeding principal entre dos padres
   */
  breed(
    parentA: AgentDNA,
    parentB: AgentDNA,
    options: BreedingOptions = { crossoverType: 'weighted' }
  ): BreedingResult {
    // Validar padres
    if (options.validateParents) {
      this.validateParents(parentA, parentB);
    }
    
    // Crossover
    let childTraits = crossover(
      parentA.traits,
      parentB.traits,
      options.crossoverType
    );
    
    // Mutación
    const { traits: mutatedTraits, mutationsApplied } = applyMutation(
      childTraits,
      options.mutationRate ?? this.mutationRate,
      options.mutationRange ?? 15
    );
    childTraits = mutatedTraits;
    
    // Construir child
    const childBase: Omit<AgentDNA, 'hash'> = {
      traits: childTraits,
      generation: Math.max(parentA.generation, parentB.generation) + 1,
      lineage: this.mergeLineage(parentA, parentB),
      mutations: countMutations(parentA.traits, parentB.traits, childTraits),
      createdAt: new Date()
    };
    
    const child: AgentDNA = {
      ...childBase,
      hash: calculateDNAHash(childBase)
    };
    
    // Calcular fitness
    const parentAFitness = calculateTotalFitness(parentA.traits);
    const parentBFitness = calculateTotalFitness(parentB.traits);
    const childFitness = calculateTotalFitness(child.traits);
    
    const result: BreedingResult = {
      child,
      parentAFitness,
      parentBFitness,
      childFitness,
      improved: childFitness > Math.max(parentAFitness, parentBFitness),
      mutationsApplied
    };
    
    // Guardar en historial
    this.history.push(result);
    
    // Auto-ajustar mutation rate
    if (this.history.length % 5 === 0) {
      this.adjustMutationRate();
    }
    
    return result;
  }
  
  /**
   * Evoluciona una población por N generaciones
   */
  breedPopulation(
    founders: AgentDNA[],
    options: PopulationOptions
  ): AgentDNA[] {
    let population = [...founders];
    
    for (let gen = 0; gen < options.generations; gen++) {
      const nextGen: AgentDNA[] = [];
      
      // Elitismo: mantener los mejores
      const eliteCount = options.elitism ?? 1;
      const sorted = [...population].sort(
        (a, b) => calculateTotalFitness(b.traits) - calculateTotalFitness(a.traits)
      );
      nextGen.push(...sorted.slice(0, eliteCount));
      
      // Breeding para llenar población
      while (nextGen.length < options.populationSize) {
        const [parentA, parentB] = this.selectParents(
          population,
          options.selectionPressure ?? 1.5
        );
        
        const result = this.breed(parentA, parentB, {
          crossoverType: options.crossoverType ?? 'weighted'
        });
        
        nextGen.push(result.child);
      }
      
      population = nextGen;
    }
    
    return population;
  }
  
  /**
   * Calcula fitness de un agente
   */
  calculateFitness(dna: AgentDNA, weights?: FitnessWeights): number {
    return calculateTotalFitness(dna.traits, weights);
  }
  
  /**
   * Obtiene historial de breeding
   */
  getHistory(): BreedingResult[] {
    return [...this.history];
  }
  
  /**
   * Obtiene mutation rate actual
   */
  getMutationRate(): number {
    return this.mutationRate;
  }
  
  // ─── Private Methods ───────────────────────────────────
  
  private validateParents(a: AgentDNA, b: AgentDNA): void {
    if (a.hash === b.hash) {
      throw new Error('Cannot breed with self');
    }
    
    if (a.lineage.includes(b.hash) || b.lineage.includes(a.hash)) {
      throw new Error('Cannot breed with direct ancestor');
    }
    
    if (Math.abs(a.generation - b.generation) > 10) {
      throw new Error('Generation gap too large (max 10)');
    }
  }
  
  private mergeLineage(a: AgentDNA, b: AgentDNA): string[] {
    const merged = new Set([...a.lineage, ...b.lineage, a.hash, b.hash]);
    return Array.from(merged);
  }
  
  private selectParents(
    population: AgentDNA[],
    pressure: number
  ): [AgentDNA, AgentDNA] {
    // Tournament selection
    const tournamentSize = Math.max(2, Math.floor(population.length * 0.3));
    
    const selectOne = (): AgentDNA => {
      const tournament = Array.from({ length: tournamentSize }, () =>
        population[Math.floor(Math.random() * population.length)]
      );
      
      tournament.sort(
        (a, b) => calculateTotalFitness(b.traits) - calculateTotalFitness(a.traits)
      );
      
      // Pressure determina qué tan probable es elegir al mejor
      const idx = Math.floor(Math.pow(Math.random(), pressure) * tournament.length);
      return tournament[idx];
    };
    
    const parentA = selectOne();
    let parentB = selectOne();
    
    // Evitar self-breeding
    let attempts = 0;
    while (parentB.hash === parentA.hash && attempts < 10) {
      parentB = selectOne();
      attempts++;
    }
    
    return [parentA, parentB];
  }
  
  private adjustMutationRate(): void {
    const recent = this.history.slice(-5);
    const improvementRate = recent.filter(r => r.improved).length / recent.length;
    
    if (improvementRate < 0.3) {
      this.mutationRate = Math.min(0.4, this.mutationRate + 0.05);
    } else if (improvementRate > 0.7) {
      this.mutationRate = Math.max(0.1, this.mutationRate - 0.05);
    }
  }
}
```

## index.ts

```typescript
// src/lib/genetic/index.ts

export * from './types';
export * from './crossover';
export * from './mutation';
export * from './fitness';
export * from './hash';
export * from './genesis';
export { GeneticEngine } from './engine';
```

## API Route (Next.js)

```typescript
// src/app/api/breeding/route.ts

import { NextRequest, NextResponse } from 'next/server';
import { GeneticEngine } from '@/lib/genetic';
import { AgentDNA, BreedingOptions } from '@/lib/genetic/types';

const engine = new GeneticEngine();

export async function POST(request: NextRequest) {
  try {
    const body = await request.json();
    
    const { parentA, parentB, options } = body as {
      parentA: AgentDNA;
      parentB: AgentDNA;
      options?: BreedingOptions;
    };
    
    if (!parentA || !parentB) {
      return NextResponse.json(
        { error: 'parentA and parentB are required' },
        { status: 400 }
      );
    }
    
    const result = engine.breed(parentA, parentB, options);
    
    return NextResponse.json({
      success: true,
      result
    });
    
  } catch (error) {
    const message = error instanceof Error ? error.message : 'Unknown error';
    return NextResponse.json(
      { error: message },
      { status: 500 }
    );
  }
}

export async function GET() {
  return NextResponse.json({
    mutationRate: engine.getMutationRate(),
    historyLength: engine.getHistory().length
  });
}
```

---

*Copia estos archivos a tu proyecto Next.js y tendrás el sistema genético completo funcionando.*
