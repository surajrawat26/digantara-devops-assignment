# Self-Hosted Services Architecture Report

## Executive Summary

This document presents the technical architecture, design decisions, and implementation challenges encountered during the deployment of a secure self-hosted services stack comprising Authelia, Gitea, Grafana, and Nginx.

## Architecture Overview

### System Architecture

The implemented solution follows a **microservices architecture** with **centralized authentication** using the following design pattern:

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Internet      │────│   Nginx Proxy    │────│   Authelia      │
│   (HTTPS)       │    │   (SSL Term.)    │    │   (Auth Server) │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                       ┌────────┼────────┐
                       │                 │
                ┌─────────────┐   ┌─────────────┐
                │   Gitea     │   │   Grafana   │
                │   (Port     │   │   (Port     │
                │   8444)     │   │   8445)     │
                └─────────────┘   └─────────────┘
```

### Key Architectural Components

#### 1. **Reverse Proxy Layer (Nginx)**

- **Purpose**: SSL termination, request routing, load balancing
- **Implementation**: Multi-server configuration with dedicated ports per service
- **Security**: HTTPS-only communication with self-signed certificates

#### 2. **Authentication Layer (Authelia)**

- **Purpose**: Centralized authentication and authorization
- **Implementation**: Forward auth pattern with Nginx auth_request module
- **Features**: Session management, user database, access control policies

#### 3. **Application Layer**

- **Gitea**: Git repository hosting service on port 8444
- **Grafana**: Monitoring and analytics platform on port 8445
- **Integration**: Both services integrate with Authelia for SSO

#### 4. **Data Persistence Layer**

- **Docker Volumes**: Persistent storage for application data
- **Configuration**: File-based configuration mounted as volumes

## Technical Decisions and Rationale

### 1. **Multi-Port vs Subpath Routing**

**Decision**: Implemented multi-port architecture (8444, 8445) instead of subpath routing (/gitea/, /grafana/)

**Rationale**:

- **Simplified Configuration**: Eliminates complex URL rewriting and path manipulation
- **Reduced Complexity**: Avoids redirect loops common with subpath configurations
- **Better Isolation**: Each service operates independently without path conflicts
- **Easier Debugging**: Clear separation of concerns for troubleshooting

**Trade-offs**:

- Multiple ports to manage vs single entry point
- Slightly more complex firewall rules
- Users need to remember different ports

### 2. **Forward Authentication vs OAuth2/OIDC**

**Decision**: Implemented Nginx forward authentication with Authelia

**Rationale**:

- **Simplicity**: Easier to configure and maintain than full OAuth2 flows
- **Performance**: Lower latency than redirect-based authentication
- **Compatibility**: Works with applications that don't natively support modern auth protocols
- **Security**: Centralizes authentication logic in a dedicated service

### 3. **Container Orchestration Choice**

**Decision**: Docker Compose instead of Kubernetes

**Rationale**:

- **Appropriate Scale**: Suitable for single-host deployments
- **Simplicity**: Lower operational overhead and complexity
- **Resource Efficiency**: No Kubernetes control plane overhead
- **Development Speed**: Faster iteration and debugging cycles

### 4. **SSL/TLS Implementation**

**Decision**: Self-signed certificates with Nginx SSL termination

**Rationale**:

- **Development Focus**: Appropriate for local/development environments
- **Security**: Maintains encryption in transit
- **Flexibility**: Easy to replace with production certificates
- **Cost**: No certificate authority costs for testing

## Implementation Challenges and Solutions

### 1. **Challenge: Redirect Loops in Grafana**

**Problem**: Infinite redirect loops when accessing Grafana through the reverse proxy

**Root Cause**:

- Grafana's subpath handling conflicted with Nginx proxy configuration
- Authentication headers not properly forwarded
- Cookie domain mismatches

**Solution Implemented**:

```yaml
# Grafana environment variables
- GF_AUTH_DISABLE_LOGIN_FORM=true
- GF_AUTH_PROXY_ENABLED=true
- GF_AUTH_PROXY_HEADER_NAME=Remote-User
```

- Disabled Grafana's built-in authentication
- Configured proper header forwarding in Nginx
- Switched to dedicated port architecture

### 2. **Challenge: Authelia Static Asset Loading**

**Problem**: Blank screens when accessing Authelia web interface

**Root Cause**:

- Nginx not properly serving Authelia's static assets (CSS, JS)
- Incorrect MIME type handling
- Subpath configuration issues

**Solution Implemented**:

```nginx
# Added to nginx.conf
include /etc/nginx/mime.types;
default_type application/octet-stream;

location /authelia {
    proxy_pass http://authelia;
    proxy_buffering off;
}
```

### 3. **Challenge: SSL Certificate Generation on Windows**

**Problem**: OpenSSL command syntax issues with Git Bash on Windows

**Root Cause**: Path conversion and escaping issues with subject parameters

**Solutions Provided**:

- PowerShell-based certificate generation
- Alternative OpenSSL syntax for Windows
- Docker-based certificate generation approach

### 4. **Challenge: Container Network Communication**

**Problem**: Services unable to communicate internally

**Root Cause**:

- Docker network isolation
- Incorrect service name resolution
- Port binding misconfigurations

**Solution Implemented**:

```yaml
# Proper network configuration
networks:
  backend:
    driver: bridge

# Consistent service naming and network attachment
services:
  authelia:
    networks:
      - backend
```

### 5. **Challenge: Environment Variable Management**

**Problem**: Sensitive data exposure and secret management

**Root Cause**: Hardcoded secrets in configuration files

**Solution Implemented**:

```yaml
# Environment-based secret injection
environment:
  - AUTHELIA_JWT_SECRET=${AUTHELIA_JWT_SECRET}
  - AUTHELIA_SESSION_SECRET=${AUTHELIA_SESSION_SECRET}
```

- External `.env` file for sensitive data
- Generated random secrets using OpenSSL

## Performance Considerations

### Resource Utilization

- **CPU**: Low to moderate usage under normal operation
- **Memory**: ~2GB total across all containers
- **Storage**: Persistent volumes for data retention
- **Network**: Internal Docker network for container communication

### Scalability Limitations

- **Single Host**: Current architecture limited to single-node deployment
- **Shared Database**: Authelia uses local SQLite database
- **No Load Balancing**: Single instance of each service

### Optimization Opportunities

- Implement proper log rotation
- Add health checks for containers
- Configure resource limits
- Implement backup strategies

## Security Analysis

### Implemented Security Measures

1. **Transport Layer**: HTTPS encryption for all communications
2. **Authentication**: Centralized user authentication via Authelia
3. **Authorization**: Role-based access control policies
4. **Session Management**: Secure session handling with proper timeouts
5. **Network Isolation**: Docker network segmentation

### Security Considerations for Production

1. **Certificate Management**: Replace self-signed certificates with CA-signed
2. **Secret Management**: Implement proper secret management system
3. **Log Security**: Centralized logging with security monitoring
4. **Network Security**: Firewall rules and network access controls
5. **Regular Updates**: Container image and dependency updates

## Lessons Learned

### Technical Insights

1. **Subpath Complexity**: URL subpath routing significantly increases configuration complexity
2. **Authentication Integration**: Forward auth pattern provides excellent balance of security and simplicity
3. **Container Orchestration**: Docker Compose remains excellent for single-host deployments
4. **Debugging Approach**: Container logs and network testing are essential for troubleshooting

### Process Improvements

1. **Incremental Development**: Building components incrementally reduces debugging complexity
2. **Documentation**: Clear documentation crucial for complex multi-service deployments
3. **Testing Strategy**: Local SSL testing requires careful certificate handling
4. **Configuration Management**: Environment-based configuration improves flexibility

## Conclusion

The implemented architecture successfully addresses the requirements for a secure, self-hosted service stack. The decision to use a multi-port approach significantly reduced complexity while maintaining security and functionality. Key success factors included:

1. **Pragmatic Architectural Choices**: Selecting appropriate technologies for the scale and requirements
2. **Iterative Problem Solving**: Systematically addressing configuration challenges
3. **Security-First Approach**: Implementing proper authentication and encryption throughout
4. **Comprehensive Documentation**: Ensuring reproducible deployments and maintenance procedures

The resulting system provides a solid foundation for self-hosted services with clear paths for future enhancement and scaling.
