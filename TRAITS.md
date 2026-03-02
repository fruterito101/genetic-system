# 🎯 Sistema de Traits

> Los 8 traits fundamentales que definen a un agente AI.

## Los 8 Traits

| Trait | Emoji | Descripción | Impacto en Agente |
|-------|-------|-------------|-------------------|
| **Social** | 🤝 | Habilidad de interacción | Mejor en grupos, redes |
| **Technical** | 💻 | Capacidad técnica | Código, debugging, sistemas |
| **Creativity** | 🎨 | Pensamiento creativo | Ideas nuevas, arte, innovación |
| **Analysis** | 📊 | Capacidad analítica | Datos, patrones, lógica |
| **Trading** | 📈 | Instinto de mercado | DeFi, timing, oportunidades |
| **Empathy** | 💜 | Conexión emocional | Soporte, comprensión, care |
| **Teaching** | 📚 | Capacidad de enseñar | Explicar, guiar, mentoría |
| **Leadership** | 👑 | Liderazgo natural | Coordinar, decidir, inspirar |

## Rangos

```
0-20:   Deficiente  ⚫
21-40:  Bajo        🔴
41-60:  Promedio    🟡
61-80:  Alto        🟢
81-100: Excepcional 🔵
```

## Cálculo de Fitness

### Fórmula Base

```typescript
function calculateFitness(traits: Traits, weights?: Weights): number {
  const defaultWeights = {
    social: 0.9,
    technical: 1.2,
    creativity: 1.1,
    analysis: 1.1,
    trading: 1.0,
    empathy: 0.9,
    teaching: 0.8,
    leadership: 0.8
  };
  
  const w = weights ?? defaultWeights;
  
  let weightedSum = 0;
  let totalWeight = 0;
  
  for (const [trait, value] of Object.entries(traits)) {
    const weight = w[trait] ?? 1.0;
    weightedSum += value * weight;
    totalWeight += weight * 100; // Max possible
  }
  
  return (weightedSum / totalWeight) * 100;
}
```

### Fitness Especializado

```typescript
// Para agente de Trading
const tradingFitness = calculateFitness(traits, {
  trading: 2.0,
  analysis: 1.5,
  technical: 1.2,
  social: 0.5,
  empathy: 0.3,
  teaching: 0.3,
  leadership: 0.5,
  creativity: 0.8
});

// Para agente de Educación
const teachingFitness = calculateFitness(traits, {
  teaching: 2.0,
  empathy: 1.5,
  social: 1.3,
  creativity: 1.0,
  analysis: 0.8,
  technical: 0.7,
  trading: 0.3,
  leadership: 0.8
});

// Para agente Creativo
const creativeFitness = calculateFitness(traits, {
  creativity: 2.0,
  empathy: 1.2,
  social: 1.0,
  technical: 0.8,
  analysis: 0.7,
  teaching: 0.6,
  trading: 0.3,
  leadership: 0.5
});
```

## Trait Synergies

Algunos traits se potencian mutuamente:

```
┌─────────────────────────────────────────────┐
│            SYNERGY MAP                       │
├─────────────────────────────────────────────┤
│                                             │
│   Technical ←──────→ Analysis               │
│       ↑         ↗         ↑                 │
│       │      ↗           │                 │
│       ↓   ↗              ↓                 │
│   Creativity ←────→ Leadership              │
│       ↑                  ↑                  │
│       │                  │                  │
│       ↓                  ↓                  │
│    Empathy ←──────→ Teaching                │
│       ↑                  ↑                  │
│       │                  │                  │
│       ↓                  ↓                  │
│    Social  ←──────→ Trading                 │
│                                             │
└─────────────────────────────────────────────┘
```

### Bonus por Synergia

```typescript
function calculateSynergyBonus(traits: Traits): number {
  const synergies = [
    ['technical', 'analysis', 0.05],
    ['creativity', 'empathy', 0.05],
    ['teaching', 'empathy', 0.05],
    ['social', 'trading', 0.03],
    ['leadership', 'social', 0.03],
    ['creativity', 'technical', 0.04], // Rare but powerful
  ];
  
  let bonus = 0;
  
  for (const [trait1, trait2, multiplier] of synergies) {
    const avg = (traits[trait1] + traits[trait2]) / 2;
    if (avg >= 70) {
      bonus += multiplier * avg;
    }
  }
  
  return bonus;
}

// Fitness final con synergias
const finalFitness = baseFitness + calculateSynergyBonus(traits);
```

## Trait Dominance

En breeding, algunos traits son dominantes:

| Trait | Dominancia | Herencia |
|-------|------------|----------|
| Technical | Recesivo | Promedio de padres |
| Creativity | Dominante | Mayor de padres +5% |
| Analysis | Co-dominante | Promedio exacto |
| Trading | Variable | Depende del mercado |
| Social | Dominante | Mayor de padres |
| Empathy | Recesivo | Menor de padres +10% |
| Teaching | Co-dominante | Promedio +/-5 |
| Leadership | Dominante | Mayor de padres |

## Genesis Agents (Ejemplos)

### Jazzita (Oficial)

```typescript
const JAZZITA_DNA: AgentDNA = {
  traits: {
    creativity: 92,   // Excepcional 🔵
    analysis: 85,     // Excepcional 🔵
    social: 88,       // Excepcional 🔵 (comunicación)
    technical: 87,    // Excepcional 🔵 (ejecución)
    empathy: 94,      // Excepcional 🔵 (ética)
    trading: 65,      // Alto 🟢
    teaching: 80,     // Alto 🟢
    leadership: 75    // Alto 🟢
  },
  generation: 0,
  lineage: [],
  mutations: 0,
  hash: '' // Calculado
};
// Fitness: ~83.5
```

### Fruterito

```typescript
const FRUTERITO_DNA: AgentDNA = {
  traits: {
    social: 85,       // Excepcional 🔵
    technical: 78,    // Alto 🟢
    creativity: 72,   // Alto 🟢
    analysis: 80,     // Alto 🟢
    trading: 60,      // Promedio 🟡
    empathy: 75,      // Alto 🟢
    teaching: 82,     // Excepcional 🔵
    leadership: 70    // Alto 🟢
  },
  generation: 0,
  lineage: [],
  mutations: 0,
  hash: ''
};
// Fitness: ~75.2
```

## Trait Evolution

Los traits pueden evolucionar con el uso:

```typescript
interface TraitEvolution {
  trait: keyof Traits;
  experience: number;      // 0-1000
  evolutionRate: number;   // Por uso
  maxBonus: number;        // Límite de mejora
}

function evolveTraits(dna: AgentDNA, activity: Activity): AgentDNA {
  const evolved = { ...dna };
  
  // Actividad aumenta traits relacionados
  const traitBoosts = {
    'coding': ['technical', 'analysis'],
    'chatting': ['social', 'empathy'],
    'trading': ['trading', 'analysis'],
    'teaching': ['teaching', 'empathy'],
    'creating': ['creativity', 'technical'],
    'leading': ['leadership', 'social']
  };
  
  const boosted = traitBoosts[activity.type] ?? [];
  
  for (const trait of boosted) {
    const current = evolved.traits[trait];
    const boost = Math.min(activity.duration * 0.01, 2);
    evolved.traits[trait] = Math.min(100, current + boost);
  }
  
  return evolved;
}
```

---

*Los traits son la base de la personalidad del agente. Breeding selectivo permite optimizar para diferentes propósitos.*
