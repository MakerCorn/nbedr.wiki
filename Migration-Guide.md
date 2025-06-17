<!-- This page is auto-generated from the nBedR repository -->
<!-- Last updated: 2025-06-17 02:57 UTC -->
<!-- Source: docs/MIGRATION_GUIDE.md -->
# Migration Guide - Legacy API to New Provider System

## Table of Contents

- [Migration Guide - Legacy API to New Provider System](#migration-guide---legacy-api-to-new-provider-system)
  - [🎯 **Overview of Changes**](#overview-of-changes)
    - [**Key Benefits of New API**:](#key-benefits-of-new-api)
  - [🔄 **API Migration Examples**](#api-migration-examples)
    - [**1. Basic Embedding Generation**](#1-basic-embedding-generation)
- [Create client](#create-client)
- [Generate embeddings](#generate-embeddings)
- [Use embeddings](#use-embeddings)
- [Create configuration](#create-configuration)
- [Create provider](#create-provider)
- [Generate embeddings](#generate-embeddings)
- [Use embeddings](#use-embeddings)
- [Access additional information](#access-additional-information)
    - [**2. Configuration Management**](#2-configuration-management)
- [Set environment variables](#set-environment-variables)
- [Create client (reads from environment)](#create-client-reads-from-environment)
- [Option 1: Direct configuration](#option-1-direct-configuration)
- [Option 2: From environment variables](#option-2-from-environment-variables)
- [Option 3: Using get_config with overrides](#option-3-using-get_config-with-overrides)
    - [**3. Multiple Provider Support**](#3-multiple-provider-support)
- [Only OpenAI was supported](#only-openai-was-supported)
- [OpenAI](#openai)
- [Azure OpenAI](#azure-openai)
- [AWS Bedrock](#aws-bedrock)
- [Local Ollama](#local-ollama)
    - [**4. Error Handling and Fallbacks**](#4-error-handling-and-fallbacks)
- [Automatic fallback to mock embeddings on API failure](#automatic-fallback-to-mock-embeddings-on-api-failure)
- [Always returns valid EmbeddingResult, even on API failure](#always-returns-valid-embeddingresult-even-on-api-failure)
- [Check if fallback was used](#check-if-fallback-was-used)
  - [🔧 **Configuration Migration**](#configuration-migration)
    - [**Environment Variables**](#environment-variables)
    - [**Configuration Files**](#configuration-files)
  - [🚀 **Advanced Features Migration**](#advanced-features-migration)
    - [**1. Rate Limiting**](#1-rate-limiting)
    - [**2. Custom Embedding Prompts**](#2-custom-embedding-prompts)
- [Set custom prompt template](#set-custom-prompt-template)
    - [**3. Multi-Instance Coordination**](#3-multi-instance-coordination)
- [Automatic coordination when running multiple instances](#automatic-coordination-when-running-multiple-instances)
- [No code changes needed - coordination is automatic](#no-code-changes-needed---coordination-is-automatic)
  - [🔄 **Step-by-Step Migration Process**](#step-by-step-migration-process)
    - [**Step 1: Update Dependencies**](#step-1-update-dependencies)
- [Update to latest version](#update-to-latest-version)
- [Install with all providers](#install-with-all-providers)
    - [**Step 2: Update Imports**](#step-2-update-imports)
- [Old imports (still work for backward compatibility)](#old-imports-still-work-for-backward-compatibility)
- [New imports (recommended)](#new-imports-recommended)
    - [**Step 3: Update Configuration**](#step-3-update-configuration)
- [Replace direct client creation](#replace-direct-client-creation)
- [OLD:](#old)
- [NEW:](#new)
    - [**Step 4: Update API Calls**](#step-4-update-api-calls)
- [Replace embedding generation calls](#replace-embedding-generation-calls)
- [OLD:](#old)
- [NEW:](#new)
    - [**Step 5: Update Error Handling**](#step-5-update-error-handling)
- [Enhanced error handling with automatic fallbacks](#enhanced-error-handling-with-automatic-fallbacks)
  - [🧪 **Testing Migration**](#testing-migration)
    - [**Update Test Code**](#update-test-code)
  - [🔍 **Backward Compatibility**](#backward-compatibility)
    - [**Legacy API Still Supported**](#legacy-api-still-supported)
- [This still works exactly as before](#this-still-works-exactly-as-before)
    - [**Gradual Migration**](#gradual-migration)
  - [🎯 **Migration Checklist**](#migration-checklist)
  - [🆘 **Troubleshooting**](#troubleshooting)
    - [**Common Migration Issues**](#common-migration-issues)
- [If you get import errors, ensure you have the latest version](#if-you-get-import-errors-ensure-you-have-the-latest-version)
- [Check version](#check-version)
- [Validate your configuration](#validate-your-configuration)
- [Both APIs work side by side](#both-apis-work-side-by-side)
- [Use whichever you prefer](#use-whichever-you-prefer)
  - [📚 **Additional Resources**](#additional-resources)

---


This guide helps you migrate from the legacy embedding client API to the new multi-provider system introduced in the latest version.

## 🎯 **Overview of Changes**

The new version introduces a comprehensive embedding provider system that supports 7 different providers while maintaining backward compatibility with the legacy API.

### **Key Benefits of New API**:
- **Multi-Provider Support**: OpenAI, Azure OpenAI, AWS Bedrock, Google Vertex AI, LMStudio, Ollama, Llama.cpp
- **Unified Interface**: Consistent API across all providers
- **Enhanced Configuration**: Flexible, validated configuration system
- **Better Error Handling**: Robust error handling with fallback behavior
- **Type Safety**: Complete MyPy compliance with proper type annotations
- **Security Hardening**: Comprehensive security fixes and best practices

## 🔄 **API Migration Examples**

### **1. Basic Embedding Generation**

#### **Before (Legacy API)**:
```python
from core.clients.openai_client import EmbeddingClient

# Create client
client = EmbeddingClient()

# Generate embeddings
texts = ["Hello world", "How are you?"]
embeddings = await client.generate_embeddings(texts)

# Use embeddings
for i, embedding in enumerate(embeddings):
    print(f"Text: {texts[i]}")
    print(f"Embedding dimensions: {len(embedding)}")
```

#### **After (New API)**:
```python
from core.clients import create_provider_from_config
from core.config import EmbeddingConfig

# Create configuration
config = EmbeddingConfig(
    provider="openai",
    api_key="your-api-key",
    model="text-embedding-3-small",
    dimensions=1536
)

# Create provider
provider = create_provider_from_config(config)

# Generate embeddings
texts = ["Hello world", "How are you?"]
result = await provider.generate_embeddings(texts)

# Use embeddings
for i, embedding in enumerate(result.embeddings):
    print(f"Text: {texts[i]}")
    print(f"Embedding dimensions: {len(embedding)}")
    
# Access additional information
print(f"Model used: {result.model}")
print(f"Token usage: {result.usage}")
```

### **2. Configuration Management**

#### **Before (Legacy API)**:
```python
import os

# Set environment variables
os.environ["OPENAI_API_KEY"] = "your-api-key"
os.environ["EMBEDDING_MODEL"] = "text-embedding-ada-002"

# Create client (reads from environment)
client = EmbeddingClient()
```

#### **After (New API)**:
```python
from core.config import EmbeddingConfig, get_config

# Option 1: Direct configuration
config = EmbeddingConfig(
    provider="openai",
    api_key="your-api-key",
    model="text-embedding-3-small",
    dimensions=1536,
    batch_size=100,
    rate_limit_enabled=True
)

# Option 2: From environment variables
config = EmbeddingConfig.from_env()

# Option 3: Using get_config with overrides
config = get_config(
    provider="openai",
    model="text-embedding-3-large"
)
```

### **3. Multiple Provider Support**

#### **Before (Legacy API)**:
```python
# Only OpenAI was supported
from core.clients.openai_client import EmbeddingClient

client = EmbeddingClient()
embeddings = await client.generate_embeddings(texts)
```

#### **After (New API)**:
```python
from core.clients import create_provider_from_config
from core.config import EmbeddingConfig

# OpenAI
openai_config = EmbeddingConfig(provider="openai", api_key="key")
openai_provider = create_provider_from_config(openai_config)

# Azure OpenAI
azure_config = EmbeddingConfig(
    provider="azure_openai",
    api_key="key",
    azure_endpoint="https://your-resource.openai.azure.com/",
    azure_deployment="your-deployment"
)
azure_provider = create_provider_from_config(azure_config)

# AWS Bedrock
bedrock_config = EmbeddingConfig(
    provider="aws_bedrock",
    aws_region="us-east-1",
    model="amazon.titan-embed-text-v1"
)
bedrock_provider = create_provider_from_config(bedrock_config)

# Local Ollama
ollama_config = EmbeddingConfig(
    provider="ollama",
    model="nomic-embed-text",
    ollama_base_url="http://localhost:11434"
)
ollama_provider = create_provider_from_config(ollama_config)
```

### **4. Error Handling and Fallbacks**

#### **Before (Legacy API)**:
```python
try:
    embeddings = await client.generate_embeddings(texts)
except Exception as e:
    print(f"Error: {e}")
    # Manual fallback handling
```

#### **After (New API)**:
```python
# Automatic fallback to mock embeddings on API failure
result = await provider.generate_embeddings(texts)

# Always returns valid EmbeddingResult, even on API failure
print(f"Generated {len(result.embeddings)} embeddings")
print(f"Model: {result.model}")

# Check if fallback was used
if result.usage.get("fallback_used"):
    print("Warning: Using mock embeddings due to API failure")
```

## 🔧 **Configuration Migration**

### **Environment Variables**

#### **Before**:
```bash
export OPENAI_API_KEY="your-key"
export EMBEDDING_MODEL="text-embedding-ada-002"
export EMBEDDING_DIMENSIONS="1536"
```

#### **After**:
```bash
export EMBEDDING_PROVIDER="openai"
export OPENAI_API_KEY="your-key"
export EMBEDDING_MODEL="text-embedding-3-small"
export EMBEDDING_DIMENSIONS="1536"
export BATCH_SIZE="100"
export RATE_LIMIT_ENABLED="true"
```

### **Configuration Files**

#### **Before (Limited)**:
```json
{
  "api_key": "your-key",
  "model": "text-embedding-ada-002"
}
```

#### **After (Comprehensive)**:
```json
{
  "provider": "openai",
  "api_key": "your-key",
  "model": "text-embedding-3-small",
  "dimensions": 1536,
  "batch_size": 100,
  "max_workers": 4,
  "rate_limit_enabled": true,
  "rate_limit_requests_per_minute": 500,
  "rate_limit_tokens_per_minute": 350000,
  "chunk_size": 512,
  "chunking_strategy": "semantic"
}
```

## 🚀 **Advanced Features Migration**

### **1. Rate Limiting**

#### **New Feature (Not Available Before)**:
```python
from core.config import EmbeddingConfig

config = EmbeddingConfig(
    provider="openai",
    api_key="your-key",
    rate_limit_enabled=True,
    rate_limit_requests_per_minute=500,
    rate_limit_tokens_per_minute=350000,
    rate_limit_strategy="sliding_window"
)

provider = create_provider_from_config(config)
```

### **2. Custom Embedding Prompts**

#### **New Feature (Not Available Before)**:
```python
# Set custom prompt template
config = EmbeddingConfig(
    provider="openai",
    api_key="your-key",
    embedding_prompt_template="templates/medical_template.txt",
    embedding_custom_variables={"domain": "healthcare"}
)
```

### **3. Multi-Instance Coordination**

#### **New Feature (Not Available Before)**:
```python
# Automatic coordination when running multiple instances
# No code changes needed - coordination is automatic
```

## 🔄 **Step-by-Step Migration Process**

### **Step 1: Update Dependencies**
```bash
# Update to latest version
pip install --upgrade nbedr

# Install with all providers
pip install nbedr[all]
```

### **Step 2: Update Imports**
```python
# Old imports (still work for backward compatibility)
from core.clients.openai_client import EmbeddingClient

# New imports (recommended)
from core.clients import create_provider_from_config
from core.config import EmbeddingConfig
```

### **Step 3: Update Configuration**
```python
# Replace direct client creation
# OLD:
client = EmbeddingClient()

# NEW:
config = EmbeddingConfig(provider="openai", api_key="your-key")
provider = create_provider_from_config(config)
```

### **Step 4: Update API Calls**
```python
# Replace embedding generation calls
# OLD:
embeddings = await client.generate_embeddings(texts)

# NEW:
result = await provider.generate_embeddings(texts)
embeddings = result.embeddings  # Extract embeddings if needed
```

### **Step 5: Update Error Handling**
```python
# Enhanced error handling with automatic fallbacks
try:
    result = await provider.generate_embeddings(texts)
    if result.usage.get("fallback_used"):
        logger.warning("Using mock embeddings due to API failure")
except Exception as e:
    logger.error(f"Embedding generation failed: {e}")
```

## 🧪 **Testing Migration**

### **Update Test Code**

#### **Before**:
```python
from unittest.mock import Mock
from core.clients.openai_client import EmbeddingClient

def test_embeddings():
    client = EmbeddingClient()
    # Test code...
```

#### **After**:
```python
from unittest.mock import Mock
from core.clients import create_provider_from_config
from core.config import EmbeddingConfig

def test_embeddings():
    config = EmbeddingConfig(provider="openai", api_key="test-key")
    provider = create_provider_from_config(config)
    # Test code...
```

## 🔍 **Backward Compatibility**

### **Legacy API Still Supported**
The legacy API continues to work without changes:

```python
# This still works exactly as before
from core.clients.openai_client import EmbeddingClient

client = EmbeddingClient()
embeddings = await client.generate_embeddings(texts)
```

### **Gradual Migration**
You can migrate gradually:
1. **Phase 1**: Update dependencies, keep existing code
2. **Phase 2**: Update configuration management
3. **Phase 3**: Update to new provider API
4. **Phase 4**: Add new features (rate limiting, multiple providers)

## 🎯 **Migration Checklist**

- [ ] **Update Dependencies**: Install latest nbedr version
- [ ] **Update Imports**: Add new provider system imports
- [ ] **Update Configuration**: Migrate to new EmbeddingConfig
- [ ] **Update API Calls**: Use new provider.generate_embeddings()
- [ ] **Update Error Handling**: Leverage automatic fallbacks
- [ ] **Update Tests**: Use new test fixtures and patterns
- [ ] **Update Environment Variables**: Add new provider-specific variables
- [ ] **Test Migration**: Verify functionality with new API
- [ ] **Add New Features**: Implement rate limiting, multiple providers as needed

## 🆘 **Troubleshooting**

### **Common Migration Issues**

#### **Import Errors**:
```python
# If you get import errors, ensure you have the latest version
pip install --upgrade nbedr

# Check version
python -c "import nbedr; print(nbedr.__version__)"
```

#### **Configuration Errors**:
```python
# Validate your configuration
config = EmbeddingConfig(provider="openai", api_key="your-key")
print(config.to_dict())  # Check configuration
```

#### **API Compatibility**:
```python
# Both APIs work side by side
from core.clients.openai_client import EmbeddingClient  # Legacy
from core.clients import create_provider_from_config    # New

# Use whichever you prefer
```

## 📚 **Additional Resources**

- **API Documentation**: See updated README.md for comprehensive examples
- **Security Guide**: See docs/SECURITY_FIXES.md for security improvements
- **Test Examples**: See tests/ directory for updated test patterns
- **Configuration Reference**: See core/config.py for all configuration options

---

**Need Help?** The migration is designed to be gradual and backward-compatible. You can migrate at your own pace while taking advantage of new features as needed.

---

📚 **Navigation**: [Home](Home) | [Development](Development-Guide) | [Deployment](Deployment-Guide) | [Security](Security)

🔗 **Links**: [Repository](https://github.com/makercorn/nbedr) | [Issues](https://github.com/makercorn/nbedr/issues) | [Releases](https://github.com/makercorn/nbedr/releases)

*Last updated: 2025-06-17 02:57 UTC*