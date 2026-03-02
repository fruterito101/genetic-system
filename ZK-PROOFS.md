# 🔐 ZK Proofs Integration

> Integración con RISC Zero para breeding verificable on-chain.

## Arquitectura ZK

```
┌─────────────────────────────────────────────────────────────┐
│                    ZK BREEDING FLOW                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   Frontend                 Backend                zkVM       │
│   ────────                 ───────               ────        │
│                                                              │
│   [Breed Request] ──────> [Fetch DNA]                        │
│                               │                              │
│                               ▼                              │
│                          [Prepare Inputs]                    │
│                               │                              │
│                               ▼                              │
│                          [RISC Zero] ───> [Execute Guest]   │
│                               │                 │            │
│                               │          ┌─────┘            │
│                               │          ▼                   │
│                               │     [Crossover]              │
│                               │          │                   │
│                               │          ▼                   │
│                               │     [Mutation]               │
│                               │          │                   │
│                               │          ▼                   │
│                               │     [Hash Child]             │
│                               │          │                   │
│                               │    ┌─────┘                   │
│                               │    ▼                         │
│                          [Receipt] ◄──────────────────      │
│                               │                              │
│                               ▼                              │
│   [TX with Proof] ◄───── [Submit to Monad]                  │
│                                                              │
│   Monad Contract                                             │
│   ──────────────                                             │
│   [Verify Proof] ──> ✓ Valid ──> [Mint Child Agent]         │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## Guest Code (Rust)

```rust
// methods/guest/src/bin/breeding.rs

#![no_main]
#![no_std]

extern crate alloc;

use alloc::vec::Vec;
use risc0_zkvm::guest::env;
use serde::{Deserialize, Serialize};
use sha2::{Sha256, Digest};

risc0_zkvm::guest::entry!(main);

#[derive(Serialize, Deserialize, Clone)]
pub struct AgentTraits {
    pub social: u8,
    pub technical: u8,
    pub creativity: u8,
    pub analysis: u8,
    pub trading: u8,
    pub empathy: u8,
    pub teaching: u8,
    pub leadership: u8,
}

#[derive(Serialize, Deserialize, Clone)]
pub struct AgentDNA {
    pub traits: AgentTraits,
    pub generation: u32,
    pub lineage: Vec<[u8; 32]>,
}

#[derive(Serialize, Deserialize)]
pub struct BreedingInput {
    pub parent_a: AgentDNA,
    pub parent_b: AgentDNA,
    pub parent_a_id: u64,
    pub parent_b_id: u64,
    pub random_seed: [u8; 32],
    pub crossover_type: u8, // 0=uniform, 1=single, 2=weighted
    pub mutation_rate: u8,  // 0-100 (percentage)
}

#[derive(Serialize, Deserialize)]
pub struct BreedingOutput {
    pub child_hash: [u8; 32],
    pub parent_a_id: u64,
    pub parent_b_id: u64,
    pub generation: u32,
    pub traits_commitment: [u8; 32], // Commitment sin revelar valores exactos
}

fn main() {
    // Read private inputs
    let input: BreedingInput = env::read();
    
    // Perform breeding
    let child_traits = match input.crossover_type {
        0 => uniform_crossover(&input.parent_a.traits, &input.parent_b.traits, &input.random_seed),
        1 => single_point_crossover(&input.parent_a.traits, &input.parent_b.traits, &input.random_seed),
        _ => weighted_crossover(&input.parent_a.traits, &input.parent_b.traits),
    };
    
    // Apply mutation
    let mutated_traits = apply_mutation(child_traits, input.mutation_rate, &input.random_seed);
    
    // Build child DNA
    let child_generation = input.parent_a.generation.max(input.parent_b.generation) + 1;
    
    let child = AgentDNA {
        traits: mutated_traits,
        generation: child_generation,
        lineage: merge_lineage(&input.parent_a, &input.parent_b),
    };
    
    // Calculate hashes
    let child_hash = hash_dna(&child);
    let traits_commitment = hash_traits(&child.traits);
    
    // Public output (DNA stays private!)
    let output = BreedingOutput {
        child_hash,
        parent_a_id: input.parent_a_id,
        parent_b_id: input.parent_b_id,
        generation: child_generation,
        traits_commitment,
    };
    
    env::commit(&output);
}

fn uniform_crossover(a: &AgentTraits, b: &AgentTraits, seed: &[u8; 32]) -> AgentTraits {
    AgentTraits {
        social: if seed[0] & 1 == 0 { a.social } else { b.social },
        technical: if seed[1] & 1 == 0 { a.technical } else { b.technical },
        creativity: if seed[2] & 1 == 0 { a.creativity } else { b.creativity },
        analysis: if seed[3] & 1 == 0 { a.analysis } else { b.analysis },
        trading: if seed[4] & 1 == 0 { a.trading } else { b.trading },
        empathy: if seed[5] & 1 == 0 { a.empathy } else { b.empathy },
        teaching: if seed[6] & 1 == 0 { a.teaching } else { b.teaching },
        leadership: if seed[7] & 1 == 0 { a.leadership } else { b.leadership },
    }
}

fn single_point_crossover(a: &AgentTraits, b: &AgentTraits, seed: &[u8; 32]) -> AgentTraits {
    let cut = (seed[0] % 8) as usize;
    let traits_a = [a.social, a.technical, a.creativity, a.analysis, a.trading, a.empathy, a.teaching, a.leadership];
    let traits_b = [b.social, b.technical, b.creativity, b.analysis, b.trading, b.empathy, b.teaching, b.leadership];
    
    let mut result = [0u8; 8];
    for i in 0..8 {
        result[i] = if i < cut { traits_a[i] } else { traits_b[i] };
    }
    
    AgentTraits {
        social: result[0],
        technical: result[1],
        creativity: result[2],
        analysis: result[3],
        trading: result[4],
        empathy: result[5],
        teaching: result[6],
        leadership: result[7],
    }
}

fn weighted_crossover(a: &AgentTraits, b: &AgentTraits) -> AgentTraits {
    // 70/30 weighted average (dominance)
    AgentTraits {
        social: weighted_avg(a.social, b.social, 70),
        technical: weighted_avg(a.technical, b.technical, 50),
        creativity: weighted_avg(a.creativity, b.creativity, 70),
        analysis: weighted_avg(a.analysis, b.analysis, 50),
        trading: weighted_avg(a.trading, b.trading, 50),
        empathy: weighted_avg(a.empathy, b.empathy, 40),
        teaching: weighted_avg(a.teaching, b.teaching, 50),
        leadership: weighted_avg(a.leadership, b.leadership, 60),
    }
}

fn weighted_avg(a: u8, b: u8, weight_a: u8) -> u8 {
    let wa = weight_a as u16;
    let wb = (100 - weight_a) as u16;
    ((a as u16 * wa + b as u16 * wb) / 100) as u8
}

fn apply_mutation(mut traits: AgentTraits, rate: u8, seed: &[u8; 32]) -> AgentTraits {
    let trait_refs = [
        &mut traits.social,
        &mut traits.technical,
        &mut traits.creativity,
        &mut traits.analysis,
        &mut traits.trading,
        &mut traits.empathy,
        &mut traits.teaching,
        &mut traits.leadership,
    ];
    
    for (i, trait_val) in trait_refs.into_iter().enumerate() {
        // Use seed bytes for deterministic "randomness"
        if seed[8 + i] % 100 < rate {
            let mutation = ((seed[16 + i] % 31) as i16) - 15; // -15 to +15
            let new_val = (*trait_val as i16 + mutation).clamp(0, 100) as u8;
            *trait_val = new_val;
        }
    }
    
    traits
}

fn merge_lineage(a: &AgentDNA, b: &AgentDNA) -> Vec<[u8; 32]> {
    let mut lineage = a.lineage.clone();
    for hash in &b.lineage {
        if !lineage.contains(hash) {
            lineage.push(*hash);
        }
    }
    lineage.push(hash_dna(a));
    lineage.push(hash_dna(b));
    lineage
}

fn hash_dna(dna: &AgentDNA) -> [u8; 32] {
    let bytes = postcard::to_allocvec(dna).unwrap();
    let mut hasher = Sha256::new();
    hasher.update(&bytes);
    hasher.finalize().into()
}

fn hash_traits(traits: &AgentTraits) -> [u8; 32] {
    let bytes = [
        traits.social,
        traits.technical,
        traits.creativity,
        traits.analysis,
        traits.trading,
        traits.empathy,
        traits.teaching,
        traits.leadership,
    ];
    let mut hasher = Sha256::new();
    hasher.update(&bytes);
    hasher.finalize().into()
}
```

## Host Code (TypeScript wrapper)

```typescript
// src/lib/zk/breeding-proof.ts

import { exec } from 'child_process';
import { promisify } from 'util';
import { writeFile, readFile, unlink } from 'fs/promises';
import { AgentDNA } from '@/lib/genetic/types';
import { randomBytes } from 'crypto';

const execAsync = promisify(exec);

interface BreedingProofInput {
  parentA: AgentDNA;
  parentB: AgentDNA;
  parentAId: bigint;
  parentBId: bigint;
  crossoverType?: 'uniform' | 'single' | 'weighted';
  mutationRate?: number;
}

interface BreedingProofOutput {
  childHash: string;
  parentAId: bigint;
  parentBId: bigint;
  generation: number;
  traitsCommitment: string;
  seal: string;
  journal: string;
  imageId: string;
}

const CROSSOVER_MAP = {
  'uniform': 0,
  'single': 1,
  'weighted': 2
};

export async function generateBreedingProof(
  input: BreedingProofInput
): Promise<BreedingProofOutput> {
  // Prepare input for RISC Zero
  const zkInput = {
    parent_a: dnaToRust(input.parentA),
    parent_b: dnaToRust(input.parentB),
    parent_a_id: input.parentAId.toString(),
    parent_b_id: input.parentBId.toString(),
    random_seed: Array.from(randomBytes(32)),
    crossover_type: CROSSOVER_MAP[input.crossoverType ?? 'weighted'],
    mutation_rate: Math.round((input.mutationRate ?? 0.25) * 100)
  };
  
  // Write input to temp file
  const inputPath = `/tmp/breeding-input-${Date.now()}.json`;
  await writeFile(inputPath, JSON.stringify(zkInput));
  
  try {
    // Run RISC Zero prover
    // Assumes you have the prover binary compiled
    const { stdout } = await execAsync(
      `RISC0_DEV_MODE=${process.env.NODE_ENV === 'development' ? '1' : '0'} ` +
      `./target/release/host prove --input ${inputPath}`,
      { cwd: process.env.RISC0_PROJECT_PATH }
    );
    
    // Parse output
    const result = JSON.parse(stdout);
    
    return {
      childHash: '0x' + Buffer.from(result.child_hash).toString('hex'),
      parentAId: BigInt(result.parent_a_id),
      parentBId: BigInt(result.parent_b_id),
      generation: result.generation,
      traitsCommitment: '0x' + Buffer.from(result.traits_commitment).toString('hex'),
      seal: '0x' + result.seal,
      journal: '0x' + result.journal,
      imageId: '0x' + result.image_id
    };
  } finally {
    // Cleanup
    await unlink(inputPath).catch(() => {});
  }
}

function dnaToRust(dna: AgentDNA) {
  return {
    traits: {
      social: dna.traits.social,
      technical: dna.traits.technical,
      creativity: dna.traits.creativity,
      analysis: dna.traits.analysis,
      trading: dna.traits.trading,
      empathy: dna.traits.empathy,
      teaching: dna.traits.teaching,
      leadership: dna.traits.leadership
    },
    generation: dna.generation,
    lineage: dna.lineage.map(h => 
      Array.from(Buffer.from(h.replace('0x', ''), 'hex'))
    )
  };
}

// For development without actual RISC Zero
export async function generateMockProof(
  input: BreedingProofInput
): Promise<BreedingProofOutput> {
  const mockHash = randomBytes(32).toString('hex');
  
  return {
    childHash: '0x' + mockHash,
    parentAId: input.parentAId,
    parentBId: input.parentBId,
    generation: Math.max(input.parentA.generation, input.parentB.generation) + 1,
    traitsCommitment: '0x' + randomBytes(32).toString('hex'),
    seal: '0x' + randomBytes(256).toString('hex'),
    journal: '0x' + randomBytes(64).toString('hex'),
    imageId: '0x' + randomBytes(32).toString('hex')
  };
}
```

## Smart Contract

```solidity
// contracts/src/ZKBreeding.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import {IRiscZeroVerifier} from "risc0/IRiscZeroVerifier.sol";

contract ZKBreeding {
    IRiscZeroVerifier public immutable verifier;
    bytes32 public immutable breedingImageId;
    
    struct Agent {
        bytes32 dnaHash;
        uint32 generation;
        bytes32 traitsCommitment;
        uint256 parentA;
        uint256 parentB;
        address owner;
        uint256 createdAt;
    }
    
    mapping(uint256 => Agent) public agents;
    uint256 public nextAgentId = 1;
    
    event AgentBred(
        uint256 indexed childId,
        uint256 indexed parentA,
        uint256 indexed parentB,
        bytes32 dnaHash,
        uint32 generation
    );
    
    constructor(
        IRiscZeroVerifier _verifier,
        bytes32 _imageId
    ) {
        verifier = _verifier;
        breedingImageId = _imageId;
    }
    
    /**
     * @notice Breed two agents with ZK proof
     * @param parentAId ID of first parent
     * @param parentBId ID of second parent
     * @param seal The RISC Zero seal (proof)
     * @param journal The public outputs
     */
    function breedWithProof(
        uint256 parentAId,
        uint256 parentBId,
        bytes calldata seal,
        bytes calldata journal
    ) external returns (uint256 childId) {
        // Verify parents exist and caller owns them
        require(agents[parentAId].owner == msg.sender, "Not owner of parent A");
        require(agents[parentBId].owner == msg.sender, "Not owner of parent B");
        
        // Verify ZK proof
        verifier.verify(seal, breedingImageId, sha256(journal));
        
        // Decode journal (public outputs from ZK circuit)
        (
            bytes32 childHash,
            uint256 provenParentA,
            uint256 provenParentB,
            uint32 generation,
            bytes32 traitsCommitment
        ) = abi.decode(journal, (bytes32, uint256, uint256, uint32, bytes32));
        
        // Verify journal matches request
        require(provenParentA == parentAId, "Parent A mismatch");
        require(provenParentB == parentBId, "Parent B mismatch");
        
        // Create child agent
        childId = nextAgentId++;
        agents[childId] = Agent({
            dnaHash: childHash,
            generation: generation,
            traitsCommitment: traitsCommitment,
            parentA: parentAId,
            parentB: parentBId,
            owner: msg.sender,
            createdAt: block.timestamp
        });
        
        emit AgentBred(childId, parentAId, parentBId, childHash, generation);
    }
    
    /**
     * @notice Register a genesis agent (no parents, no proof needed)
     */
    function registerGenesis(
        bytes32 dnaHash,
        bytes32 traitsCommitment
    ) external returns (uint256 agentId) {
        agentId = nextAgentId++;
        agents[agentId] = Agent({
            dnaHash: dnaHash,
            generation: 0,
            traitsCommitment: traitsCommitment,
            parentA: 0,
            parentB: 0,
            owner: msg.sender,
            createdAt: block.timestamp
        });
    }
    
    /**
     * @notice Transfer agent ownership
     */
    function transfer(uint256 agentId, address to) external {
        require(agents[agentId].owner == msg.sender, "Not owner");
        agents[agentId].owner = to;
    }
    
    /**
     * @notice Get agent details
     */
    function getAgent(uint256 agentId) external view returns (Agent memory) {
        return agents[agentId];
    }
}
```

## Uso Completo

```typescript
// src/app/api/breeding/zk/route.ts

import { NextRequest, NextResponse } from 'next/server';
import { GeneticEngine } from '@/lib/genetic';
import { generateBreedingProof, generateMockProof } from '@/lib/zk/breeding-proof';

const engine = new GeneticEngine();

export async function POST(request: NextRequest) {
  try {
    const { parentA, parentB, parentAId, parentBId, options } = await request.json();
    
    // 1. Perform breeding locally (for DNA)
    const result = engine.breed(parentA, parentB, options);
    
    // 2. Generate ZK proof
    const proof = process.env.RISC0_DEV_MODE === '1'
      ? await generateMockProof({ parentA, parentB, parentAId, parentBId })
      : await generateBreedingProof({ parentA, parentB, parentAId, parentBId, ...options });
    
    return NextResponse.json({
      success: true,
      child: result.child,
      proof: {
        seal: proof.seal,
        journal: proof.journal,
        imageId: proof.imageId
      },
      // For frontend to submit to contract
      contractCall: {
        method: 'breedWithProof',
        args: [parentAId, parentBId, proof.seal, proof.journal]
      }
    });
    
  } catch (error) {
    return NextResponse.json(
      { error: error instanceof Error ? error.message : 'Unknown error' },
      { status: 500 }
    );
  }
}
```

---

*ZK proofs permiten breeding verificable on-chain sin revelar el DNA exacto de los agentes.*
