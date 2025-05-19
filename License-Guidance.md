# GPL 2.0 Licensing Analysis for Commercial ROS2 Robot Software System

## Executive Summary

**Bottom Line:** Using the GPL 2.0 licensed `fast_lio` package in your commercial ROS2 system creates significant licensing obligations that could require your entire proprietary software stack to be released under GPL 2.0, depending on the specific integration architecture.

## Key Legal Findings

### 1. GPL 2.0 Core Requirements

GPL 2.0 is a strong copyleft license that requires any derivative work based on GPL 2.0 licensed code to be licensed as a whole under the same GPL 2.0 terms. If you distribute a modified program commercially, you must make the source code available to users under the GPL, and they must be allowed to redistribute and modify it as described in the GPL.

### 2. What Constitutes a "Derivative Work"

The GPL itself does not clearly explain the scope of its copyleft effect. Instead, this depends entirely on what copyright law considers to be a derivative work. However, the general understanding in the open source community is that the GPL applies roughly on a per-process level. If a program is designed to link to a GPL-covered library (statically or dynamically), then the entire program would be GPL-covered.

### 3. Process Isolation and ROS2 Messaging

**Critical Analysis for Your Situation:**

Since ROS nodes communicate via TCP and live in completely separate processes (and hence are separate binaries), the GPL cannot cross the process boundary and "infect" other pieces of software. However, if your program requires that the GPL'd node be running, one could argue that you're "linking against" it.

The FSF has stated: "By contrast, pipes, sockets and command-line arguments are communication mechanisms normally used between two separate programs. So when they are used for communication, the modules normally are separate programs. But if the semantics of the communication are intimate enough, exchanging complex internal data structures, that too could be a basis to consider the two parts as combined into a larger program."

### 4. Legal Expert Opinion on Process Isolation

Lawrence Rosen, former general counsel of the Open Source Initiative, argues that "the meaning of derivative work will not be broadened to include software created by linking to library programs that were designed and intended to be used as library programs". In most cases we shouldn't care how the linkage between separate programs was technically done, unless that fact helps to determine whether the creators of the programs designed them with some apparent common understanding of what a derivative work would look like.

## Risk Assessment Matrix

### **High Risk Scenarios**
- **Direct linking**: If any of your proprietary code directly links (statically or dynamically) to `fast_lio`
- **Code modification**: If you modify the `fast_lio` source code in any way
- **Tight coupling**: If your system cannot function without `fast_lio` and uses complex data structures specific to `fast_lio`

### **Medium Risk Scenarios**
- **ROS2 dependency**: If your system declares `fast_lio` as a formal ROS2 dependency and requires it to be present
- **Custom message interfaces**: If you create custom message types specifically designed for `fast_lio` communication

### **Lower Risk Scenarios**
- **Process isolation**: If `fast_lio` runs as a completely separate ROS2 node/process
- **Standard message types**: If communication uses only standard ROS2 message types (e.g., `sensor_msgs`, `geometry_msgs`)
- **Optional operation**: If your system can function without `fast_lio` present

## Recommended Mitigation Strategies

### 1. **Process Isolation Architecture** (Recommended)
- Deploy `fast_lio` as a completely separate ROS2 node
- Communicate only through standard ROS2 topics using standard message types
- Ensure the GPL component and proprietary components are in entirely separate programs, which would be fine under GPL's "mere aggregation" provisions
- Document that `fast_lio` is not required for core system functionality

### 2. **Distribution Strategy**
- Distribute `fast_lio` separately from your proprietary software
- Provide the source code for the GPL'd package when requested
- Include proper GPL license notices and source code access information
- Consider a modular deployment where customers can optionally install `fast_lio`

### 3. **Legal Documentation**
- Clearly document that `fast_lio` is a separate, optional component
- Draft customer agreements that clarify the separate licensing of components
- Include GPL license text and source code availability notices in documentation

### 4. **Alternative Solutions (Long-term)**
- **Dual licensing**: Contact the `fast_lio` authors about obtaining a commercial license
- **Replacement**: Develop or source an alternative SLAM solution under a permissive license
- **Contributing back**: If you modify `fast_lio`, contribute improvements back to the community

## Commercial Distribution Requirements

If you distribute your system commercially with `fast_lio`:

1. **Source Code Access**: You must provide written offer to distribute the source code of the GPL'd package when requested
2. **License Notice**: Include the full GPL 2.0 license text
3. **No Additional Restrictions**: Cannot add additional restrictions on use, copying or modification other than what is in the GPL 2.0

## Internal Use vs. Distribution

**Important Distinction**: Since you are not distributing the software to anyone outside your organisation, there is no requirement to make the source code for your changes available. GPL software can be used anywhere, without restrictions. Software licensed with any GNU license can be used and even modified everywhere, including in a corporate environment, without any restrictions.

## Docker Container Distribution Considerations

### **Critical Docker-Specific Requirements**

**Container Distribution = Software Distribution**: Distributing container images is considered distribution under all relevant open source licenses, triggering compliance obligations. When you distribute Docker containers commercially, you're distributing all software within those containers.

**Key Legal Findings for Containers**:

1. **Aggregate Work Status**: Container images are treated as "mere aggregation" rather than derivative works. You can distribute software with different licenses side by side in the same container

2. **Individual License Compliance**: You must comply with the license for every software in the image. For GPL-covered software, this means providing recipients a copy of the license and source code

3. **Ubuntu Base Image Implications**: Ubuntu contains packages under various licenses (GPL, LGPL, Apache, etc.). Each individual package has its copyright file under /usr/share/doc/PACKAGE/copyright

### **NVIDIA Container Licensing**

**NVIDIA Container Runtime**: NVIDIA Docker runtime and toolkit are licensed under Apache 2.0, which is permissive for commercial use and distribution

**NVIDIA Deep Learning Containers**: NVIDIA's proprietary containers come with specific licensing requirements including:
- Permission to deploy containers on infrastructure you own/lease to offer services to third parties
- Requirement that services must have "material additional functionality beyond the included portions"
- Cannot distribute NVIDIA containers as stand-alone products

**GPU Requirements**: NVIDIA proprietary software in containers is licensed only to run on systems with NVIDIA GPUs, but may be present on systems without GPUs as long as it's not running

## Concrete Distribution Requirements for Your Docker Container

### **1. License Documentation Requirements**
- **Create comprehensive license inventory**: List all included software and their licenses, similar to how browsers like Firefox or Chrome handle this
- **Include GPL license texts**: Provide full GPL 2.0 license text for any GPL components
- **Ubuntu package documentation**: Document Ubuntu base packages and refer to their individual licenses

### **2. Source Code Availability**
- **GPL components**: Must provide source code for any GPL-licensed packages in your container
- **fast_lio specifically**: Since it's GPL 2.0, you must:
  - Include full source code in your distribution, OR
  - Provide written offer to supply source code to any third party upon request
  - Ensure source code remains available for at least 3 years

### **3. Container Architecture Compliance Strategy**

**Process Isolation Approach** (Strongly Recommended):
```dockerfile
# Multi-stage build separating GPL components
FROM nvidia/cuda:11.8-runtime-ubuntu20.04 as base
# Install your proprietary software

FROM base as gpl-component  
# Install fast_lio and its dependencies in separate layer
# This component runs as isolated ROS2 node

FROM base as final
# Combine layers without direct linking
# Document separation clearly
```

**Documentation Requirements in Container**:
```
/opt/licenses/
├── LICENSE-OVERVIEW.md          # Summary of all licenses
├── gpl-components/
│   ├── fast_lio-LICENSE.txt     # Full GPL 2.0 text
│   ├── fast_lio-sources/        # Source code or download links
│   └── ubuntu-packages.txt      # List of GPL packages from Ubuntu
├── nvidia-LICENSE.txt           # NVIDIA container license
└── proprietary-LICENSE.txt     # Your software license
```

## Recommendations for Software Architect and Lead

### **Immediate Actions**
1. **Container Architecture**: Design multi-stage Docker build to clearly separate GPL and proprietary components
2. **License Audit**: Scan entire container image for all open source packages and their licenses
3. **Source Code Repository**: Establish system to provide source code for all GPL components upon request
4. **Documentation**: Create comprehensive license inventory within container image

### **Distribution Compliance**
1. **Container Registry Strategy**: Consider whether to:
   - Distribute complete container images (requires full compliance)
   - Provide Dockerfiles for users to build (shares compliance responsibility)
   - Offer modular containers where GPL components are optional

2. **Service Architecture**: Structure your offering so GPL components provide foundational services, not core product features

### **Risk Mitigation**
1. **Legal Review**: Obtain legal opinion specifically covering Docker container distribution
2. **Compliance Automation**: Implement tools to automatically track licenses of all container components
3. **Alternative Assessment**: Evaluate permissive-licensed alternatives to reduce compliance burden

### **Long-term Strategy**
1. **Modular Distribution**: Consider offering your software with optional GPL components
2. **Upstream Collaboration**: Engage with fast_lio maintainers about dual licensing options
3. **Industry Best Practices**: Follow established patterns from other commercial robotics Docker distributions

## Conclusion

While using GPL 2.0 licensed `fast_lio` creates licensing obligations, **process isolation through separate ROS2 nodes represents a widely-accepted approach for maintaining proprietary software rights**. The key is ensuring true architectural separation and avoiding tight coupling between your proprietary code and the GPL component.

**Recommended Next Steps:**
1. Implement strict process isolation architecture
2. Obtain formal legal opinion from IP counsel
3. Document separation clearly in system architecture
4. Establish compliance procedures for GPL component distribution

---

*This analysis is based on publicly available legal precedents and expert opinions. It does not constitute legal advice. Consult with qualified intellectual property counsel for definitive legal guidance specific to your situation.*