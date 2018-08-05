# tpm-witness

A framework for securing platform modules through cryptographic sealing, state witnessing, and optimized GPU computation paths.

tpm-witness provides a comprehensive system for managing platform state, enforcing cryptographic sealing of critical modules via a Trusted Platform Module (TPM), and optimizing system processes using GPU resources. It integrates system monitoring, cryptographic signing operations, networking interfaces, and specialized hardware control.

## 🚀 Features

*   **Cryptographic Sealing & Witnessing:** Implements mechanisms to secure platform state and module integrity using cryptographic sealing and state witnessing techniques.
*   **TPM Integration:** Provides specific interfaces (`tpm_io_infineon.c`, `tpm_seal_example.c`) for interacting with platform modules via TPM.
*   **Optimized GPU Computation:** Utilizes dedicated CUDA kernels (`moe_kernel.cu`) and GPU architecture definitions (`gpu_architecture.c`) to provide optimized computation paths for complex system data.
*   **System State Management:** Manages complex system operational states, handles mode definitions, and provides robust locking and resource management structures.
*   **Secure Communication:** Includes modules for encrypted network communication and data handling utilities (`encrypt0_demo.c`, `tokenizer.c`, `spdm_context.c`).
*   **Arbitrary System Modules:** Supports dynamic management of system modules, demonstrating capabilities such as module identification (`module.c`) and implementation control (`implementation.c`).

## ⚙️ Setup and Build

### Prerequisites

This project requires a build environment capable of compiling C, C++, and CUDA code.
*   A C/C++ compiler (e.g., GCC).
*   CUDA toolkit.
*   A development environment with necessary header definitions (`software_header`).

### Compilation

The project compilation relies on compiling various source files which encompass cryptographic algorithms, system logic, hardware interfaces, and GPU acceleration pathways. Standard compilation paths should utilize a build system defined in `ci_workflow.yaml`.

## 📚 Documentation

### Core Modules

*   `src/tpm/*.c`: Implementations for TPM sealing and I/O operations, facilitating cryptographic security.
*   `src/crypto/*.h`/`.c`: Functions defining the framework for cryptographic operations, including specific functions for PKCS7 handling and multi-signature signing (`mldsa_sign`).
*   `src/gpu/*.c`: Definitions defining GPU architecture and geometry, enabling the system to select optimized computation paths (`kgraphics_fecs.c`).
*   `src/system/*.c`: Contains system-level implementations, state witnessing logic, mode management (`mode_manager.c`), and slow-path dispatch routines (`slowpath_dispatch.c`).
*   `src/core/*.h`/`.c`: Provides fundamental structural components like general utility definitions (`ring_list_macros.h`, `argv_parse.h`), resource management structures (`dialog_resource.rc`), and synchronization primitives (`lock_test_nvoc_h`).

## 👤 License

This project is distributed under the [Specify License Here].

## 🤝 Contributing

Contributions are welcome to enhance the sealing algorithms, expand the state witnessing capabilities, or optimize the GPU workflows. Please refer to the `ci_workflow.yaml` for contribution guidelines.