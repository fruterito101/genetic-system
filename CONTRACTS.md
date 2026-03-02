# 📜 Smart Contracts

> Contratos Solidity para Monad blockchain.

## Arquitectura de Contratos

```
┌─────────────────────────────────────────────────────────────┐
│                    CONTRACT ARCHITECTURE                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────┐      ┌─────────────────┐               │
│  │  AgentNFT       │      │  BreedingFactory │              │
│  │  (ERC-721)      │◄────►│  (Controller)    │              │
│  └────────┬────────┘      └────────┬────────┘               │
│           │                        │                         │
│           │    ┌───────────────────┘                        │
│           │    │                                             │
│           ▼    ▼                                             │
│  ┌─────────────────┐      ┌─────────────────┐               │
│  │  AgentRegistry  │      │  TraitOracle    │               │
│  │  (DNA Storage)  │◄────►│  (Reveal/Query) │               │
│  └────────┬────────┘      └─────────────────┘               │
│           │                                                  │
│           ▼                                                  │
│  ┌─────────────────┐                                        │
│  │  RiscZeroVerifier│ ◄── Pre-deployed or custom            │
│  │  (ZK Verify)     │                                       │
│  └─────────────────┘                                        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## AgentNFT.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
import "@openzeppelin/contracts/token/ERC721/extensions/ERC721Enumerable.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

/**
 * @title AgentNFT
 * @notice NFT representation of AI agents on Monad
 */
contract AgentNFT is ERC721, ERC721Enumerable, Ownable {
    
    uint256 private _nextTokenId;
    address public breedingFactory;
    address public registry;
    
    string private _baseTokenURI;
    
    // Mapping from token ID to agent metadata URI
    mapping(uint256 => string) private _tokenURIs;
    
    event AgentMinted(uint256 indexed tokenId, address indexed owner, bool isGenesis);
    event BreedingFactoryUpdated(address indexed newFactory);
    
    modifier onlyBreedingFactory() {
        require(msg.sender == breedingFactory, "Only breeding factory");
        _;
    }
    
    constructor(
        string memory name,
        string memory symbol,
        string memory baseURI
    ) ERC721(name, symbol) Ownable(msg.sender) {
        _baseTokenURI = baseURI;
    }
    
    /**
     * @notice Set breeding factory address
     */
    function setBreedingFactory(address _factory) external onlyOwner {
        breedingFactory = _factory;
        emit BreedingFactoryUpdated(_factory);
    }
    
    /**
     * @notice Set registry address
     */
    function setRegistry(address _registry) external onlyOwner {
        registry = _registry;
    }
    
    /**
     * @notice Mint genesis agent (only owner)
     */
    function mintGenesis(
        address to,
        string calldata metadataURI
    ) external onlyOwner returns (uint256 tokenId) {
        tokenId = _nextTokenId++;
        _safeMint(to, tokenId);
        _tokenURIs[tokenId] = metadataURI;
        
        emit AgentMinted(tokenId, to, true);
    }
    
    /**
     * @notice Mint bred agent (only breeding factory)
     */
    function mintBred(
        address to,
        string calldata metadataURI
    ) external onlyBreedingFactory returns (uint256 tokenId) {
        tokenId = _nextTokenId++;
        _safeMint(to, tokenId);
        _tokenURIs[tokenId] = metadataURI;
        
        emit AgentMinted(tokenId, to, false);
    }
    
    /**
     * @notice Update token URI (only owner)
     */
    function setTokenURI(uint256 tokenId, string calldata newURI) external onlyOwner {
        require(_ownerOf(tokenId) != address(0), "Token does not exist");
        _tokenURIs[tokenId] = newURI;
    }
    
    /**
     * @notice Get token URI
     */
    function tokenURI(uint256 tokenId) public view override returns (string memory) {
        require(_ownerOf(tokenId) != address(0), "Token does not exist");
        
        string memory _tokenURI = _tokenURIs[tokenId];
        if (bytes(_tokenURI).length > 0) {
            return _tokenURI;
        }
        
        return string(abi.encodePacked(_baseTokenURI, toString(tokenId)));
    }
    
    // Required overrides
    function _update(address to, uint256 tokenId, address auth)
        internal
        override(ERC721, ERC721Enumerable)
        returns (address)
    {
        return super._update(to, tokenId, auth);
    }

    function _increaseBalance(address account, uint128 value)
        internal
        override(ERC721, ERC721Enumerable)
    {
        super._increaseBalance(account, value);
    }

    function supportsInterface(bytes4 interfaceId)
        public
        view
        override(ERC721, ERC721Enumerable)
        returns (bool)
    {
        return super.supportsInterface(interfaceId);
    }
    
    function toString(uint256 value) internal pure returns (string memory) {
        if (value == 0) return "0";
        uint256 temp = value;
        uint256 digits;
        while (temp != 0) {
            digits++;
            temp /= 10;
        }
        bytes memory buffer = new bytes(digits);
        while (value != 0) {
            digits -= 1;
            buffer[digits] = bytes1(uint8(48 + uint256(value % 10)));
            value /= 10;
        }
        return string(buffer);
    }
}
```

## AgentRegistry.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/access/Ownable.sol";

/**
 * @title AgentRegistry
 * @notice Stores DNA hashes and breeding lineage
 */
contract AgentRegistry is Ownable {
    
    struct AgentData {
        bytes32 dnaHash;
        bytes32 traitsCommitment;  // Hash of traits (privacy)
        uint32 generation;
        uint256 parentA;
        uint256 parentB;
        uint256 createdAt;
        bool exists;
    }
    
    mapping(uint256 => AgentData) public agents;
    
    address public breedingFactory;
    
    event AgentRegistered(
        uint256 indexed agentId,
        bytes32 dnaHash,
        uint32 generation,
        uint256 parentA,
        uint256 parentB
    );
    
    modifier onlyBreedingFactory() {
        require(msg.sender == breedingFactory || msg.sender == owner(), "Unauthorized");
        _;
    }
    
    constructor() Ownable(msg.sender) {}
    
    function setBreedingFactory(address _factory) external onlyOwner {
        breedingFactory = _factory;
    }
    
    /**
     * @notice Register genesis agent
     */
    function registerGenesis(
        uint256 agentId,
        bytes32 dnaHash,
        bytes32 traitsCommitment
    ) external onlyOwner {
        require(!agents[agentId].exists, "Agent already exists");
        
        agents[agentId] = AgentData({
            dnaHash: dnaHash,
            traitsCommitment: traitsCommitment,
            generation: 0,
            parentA: 0,
            parentB: 0,
            createdAt: block.timestamp,
            exists: true
        });
        
        emit AgentRegistered(agentId, dnaHash, 0, 0, 0);
    }
    
    /**
     * @notice Register bred agent (only factory)
     */
    function registerBred(
        uint256 agentId,
        bytes32 dnaHash,
        bytes32 traitsCommitment,
        uint32 generation,
        uint256 parentA,
        uint256 parentB
    ) external onlyBreedingFactory {
        require(!agents[agentId].exists, "Agent already exists");
        require(agents[parentA].exists, "Parent A doesn't exist");
        require(agents[parentB].exists, "Parent B doesn't exist");
        
        agents[agentId] = AgentData({
            dnaHash: dnaHash,
            traitsCommitment: traitsCommitment,
            generation: generation,
            parentA: parentA,
            parentB: parentB,
            createdAt: block.timestamp,
            exists: true
        });
        
        emit AgentRegistered(agentId, dnaHash, generation, parentA, parentB);
    }
    
    /**
     * @notice Get agent DNA hash
     */
    function getDNAHash(uint256 agentId) external view returns (bytes32) {
        require(agents[agentId].exists, "Agent doesn't exist");
        return agents[agentId].dnaHash;
    }
    
    /**
     * @notice Get full agent data
     */
    function getAgent(uint256 agentId) external view returns (AgentData memory) {
        require(agents[agentId].exists, "Agent doesn't exist");
        return agents[agentId];
    }
    
    /**
     * @notice Check if agent exists
     */
    function exists(uint256 agentId) external view returns (bool) {
        return agents[agentId].exists;
    }
    
    /**
     * @notice Get agent lineage (parents, grandparents, etc)
     */
    function getLineage(uint256 agentId, uint8 depth) external view returns (uint256[] memory) {
        require(agents[agentId].exists, "Agent doesn't exist");
        
        uint256[] memory lineage = new uint256[](2 ** depth - 1);
        uint256 idx = 0;
        
        uint256[] memory current = new uint256[](1);
        current[0] = agentId;
        
        for (uint8 d = 0; d < depth && idx < lineage.length; d++) {
            uint256[] memory next = new uint256[](current.length * 2);
            uint256 nextIdx = 0;
            
            for (uint256 i = 0; i < current.length; i++) {
                if (current[i] != 0 && agents[current[i]].exists) {
                    uint256 pA = agents[current[i]].parentA;
                    uint256 pB = agents[current[i]].parentB;
                    
                    if (pA != 0) {
                        lineage[idx++] = pA;
                        next[nextIdx++] = pA;
                    }
                    if (pB != 0) {
                        lineage[idx++] = pB;
                        next[nextIdx++] = pB;
                    }
                }
            }
            
            current = next;
        }
        
        return lineage;
    }
}
```

## BreedingFactory.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/access/Ownable.sol";
import "@openzeppelin/contracts/utils/ReentrancyGuard.sol";

interface IAgentNFT {
    function mintBred(address to, string calldata metadataURI) external returns (uint256);
    function ownerOf(uint256 tokenId) external view returns (address);
}

interface IAgentRegistry {
    function registerBred(
        uint256 agentId,
        bytes32 dnaHash,
        bytes32 traitsCommitment,
        uint32 generation,
        uint256 parentA,
        uint256 parentB
    ) external;
    function getAgent(uint256 agentId) external view returns (
        bytes32 dnaHash,
        bytes32 traitsCommitment,
        uint32 generation,
        uint256 parentA,
        uint256 parentB,
        uint256 createdAt,
        bool exists
    );
    function exists(uint256 agentId) external view returns (bool);
}

interface IRiscZeroVerifier {
    function verify(bytes calldata seal, bytes32 imageId, bytes32 journalDigest) external view;
}

/**
 * @title BreedingFactory
 * @notice Handles agent breeding with optional ZK verification
 */
contract BreedingFactory is Ownable, ReentrancyGuard {
    
    IAgentNFT public agentNFT;
    IAgentRegistry public registry;
    IRiscZeroVerifier public verifier;
    
    bytes32 public breedingImageId;
    
    uint256 public breedingFee = 0.01 ether;
    bool public zkRequired = false;  // Can disable ZK for hackathon demo
    
    uint256 public totalBreedings;
    
    event Bred(
        uint256 indexed childId,
        uint256 indexed parentA,
        uint256 indexed parentB,
        address breeder,
        bool zkVerified
    );
    
    event BreedingFeeUpdated(uint256 newFee);
    event ZKRequirementUpdated(bool required);
    
    constructor(
        address _nft,
        address _registry,
        address _verifier,
        bytes32 _imageId
    ) Ownable(msg.sender) {
        agentNFT = IAgentNFT(_nft);
        registry = IAgentRegistry(_registry);
        verifier = IRiscZeroVerifier(_verifier);
        breedingImageId = _imageId;
    }
    
    /**
     * @notice Breed two agents WITH ZK proof
     */
    function breedWithProof(
        uint256 parentA,
        uint256 parentB,
        bytes calldata seal,
        bytes calldata journal,
        string calldata metadataURI
    ) external payable nonReentrant returns (uint256 childId) {
        require(msg.value >= breedingFee, "Insufficient fee");
        
        // Verify ownership
        require(agentNFT.ownerOf(parentA) == msg.sender, "Not owner of parent A");
        require(agentNFT.ownerOf(parentB) == msg.sender, "Not owner of parent B");
        
        // Verify ZK proof
        verifier.verify(seal, breedingImageId, sha256(journal));
        
        // Decode journal
        (
            bytes32 childDnaHash,
            uint256 provenParentA,
            uint256 provenParentB,
            uint32 generation,
            bytes32 traitsCommitment
        ) = abi.decode(journal, (bytes32, uint256, uint256, uint32, bytes32));
        
        require(provenParentA == parentA, "Parent A mismatch");
        require(provenParentB == parentB, "Parent B mismatch");
        
        // Mint NFT
        childId = agentNFT.mintBred(msg.sender, metadataURI);
        
        // Register in registry
        registry.registerBred(
            childId,
            childDnaHash,
            traitsCommitment,
            generation,
            parentA,
            parentB
        );
        
        totalBreedings++;
        
        emit Bred(childId, parentA, parentB, msg.sender, true);
        
        // Refund excess
        if (msg.value > breedingFee) {
            payable(msg.sender).transfer(msg.value - breedingFee);
        }
    }
    
    /**
     * @notice Breed WITHOUT ZK proof (for hackathon/demo)
     */
    function breedSimple(
        uint256 parentA,
        uint256 parentB,
        bytes32 childDnaHash,
        bytes32 traitsCommitment,
        uint32 generation,
        string calldata metadataURI
    ) external payable nonReentrant returns (uint256 childId) {
        require(!zkRequired, "ZK proof required");
        require(msg.value >= breedingFee, "Insufficient fee");
        
        // Verify ownership
        require(agentNFT.ownerOf(parentA) == msg.sender, "Not owner of parent A");
        require(agentNFT.ownerOf(parentB) == msg.sender, "Not owner of parent B");
        
        // Mint NFT
        childId = agentNFT.mintBred(msg.sender, metadataURI);
        
        // Register in registry
        registry.registerBred(
            childId,
            childDnaHash,
            traitsCommitment,
            generation,
            parentA,
            parentB
        );
        
        totalBreedings++;
        
        emit Bred(childId, parentA, parentB, msg.sender, false);
        
        // Refund excess
        if (msg.value > breedingFee) {
            payable(msg.sender).transfer(msg.value - breedingFee);
        }
    }
    
    // ─── Admin Functions ───────────────────────────────────
    
    function setBreedingFee(uint256 newFee) external onlyOwner {
        breedingFee = newFee;
        emit BreedingFeeUpdated(newFee);
    }
    
    function setZKRequired(bool required) external onlyOwner {
        zkRequired = required;
        emit ZKRequirementUpdated(required);
    }
    
    function setBreedingImageId(bytes32 newImageId) external onlyOwner {
        breedingImageId = newImageId;
    }
    
    function withdraw() external onlyOwner {
        payable(owner()).transfer(address(this).balance);
    }
    
    // ─── View Functions ────────────────────────────────────
    
    function getBreedingCost() external view returns (uint256) {
        return breedingFee;
    }
}
```

## Deploy Script (Foundry)

```solidity
// script/Deploy.s.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "forge-std/Script.sol";
import "../src/AgentNFT.sol";
import "../src/AgentRegistry.sol";
import "../src/BreedingFactory.sol";

contract DeployGenomad is Script {
    function run() external {
        uint256 deployerPrivateKey = vm.envUint("PRIVATE_KEY");
        address verifier = vm.envAddress("RISC_ZERO_VERIFIER");
        bytes32 imageId = vm.envBytes32("BREEDING_IMAGE_ID");
        
        vm.startBroadcast(deployerPrivateKey);
        
        // 1. Deploy NFT
        AgentNFT nft = new AgentNFT(
            "Genomad Agents",
            "GENO",
            "https://api.genomad.app/metadata/"
        );
        console.log("AgentNFT deployed:", address(nft));
        
        // 2. Deploy Registry
        AgentRegistry registry = new AgentRegistry();
        console.log("AgentRegistry deployed:", address(registry));
        
        // 3. Deploy BreedingFactory
        BreedingFactory factory = new BreedingFactory(
            address(nft),
            address(registry),
            verifier,
            imageId
        );
        console.log("BreedingFactory deployed:", address(factory));
        
        // 4. Setup permissions
        nft.setBreedingFactory(address(factory));
        nft.setRegistry(address(registry));
        registry.setBreedingFactory(address(factory));
        
        // 5. Disable ZK requirement for hackathon demo
        factory.setZKRequired(false);
        
        // 6. Register genesis agents
        bytes32 jazzitaHash = keccak256("JAZZITA_DNA");
        bytes32 fruteritoHash = keccak256("FRUTERITO_DNA");
        bytes32 jazzitaTraits = keccak256(abi.encodePacked(uint8(92), uint8(85), uint8(88), uint8(87)));
        bytes32 fruteritoTraits = keccak256(abi.encodePacked(uint8(85), uint8(78), uint8(72), uint8(80)));
        
        // Mint genesis NFTs
        uint256 jazzitaId = nft.mintGenesis(msg.sender, "https://api.genomad.app/metadata/0");
        uint256 fruteritoId = nft.mintGenesis(msg.sender, "https://api.genomad.app/metadata/1");
        
        // Register in registry
        registry.registerGenesis(jazzitaId, jazzitaHash, jazzitaTraits);
        registry.registerGenesis(fruteritoId, fruteritoHash, fruteritoTraits);
        
        console.log("Jazzita ID:", jazzitaId);
        console.log("Fruterito ID:", fruteritoId);
        
        vm.stopBroadcast();
    }
}
```

## Comandos de Deploy

```bash
# Setup environment
export PRIVATE_KEY=0x...
export MONAD_RPC=https://testnet.monad.xyz
export RISC_ZERO_VERIFIER=0x... # Or use mock
export BREEDING_IMAGE_ID=0x...

# Deploy to Monad testnet
forge script script/Deploy.s.sol:DeployGenomad \
  --rpc-url $MONAD_RPC \
  --broadcast \
  --verify

# Verify contracts
forge verify-contract <ADDRESS> AgentNFT --chain monad-testnet
```

## Gas Estimates

| Operation | Gas | Cost @ 1 gwei |
|-----------|-----|---------------|
| Deploy AgentNFT | ~2.5M | ~$0.10 |
| Deploy Registry | ~1.5M | ~$0.06 |
| Deploy Factory | ~2.0M | ~$0.08 |
| Mint Genesis | ~150K | ~$0.006 |
| Breed (simple) | ~200K | ~$0.008 |
| Breed (ZK) | ~400K | ~$0.016 |

**Total deploy: ~$0.30** (muy barato en Monad)

---

*Contratos listos para deploy en Monad testnet. El factory soporta breeding con y sin ZK proof.*
