## Structure `sockaddr`
La structure `sockaddr` est une structure générique pour toutes les adresses de socket. Les structures spécifiques telles que `sockaddr_in` (pour IPv4) ou `sockaddr_in6` (pour IPv6) peuvent être utilisées et converties en `sockaddr` via un cast.

### Exemple pour IPv4
```c
struct sockaddr_in {
    sa_family_t    sin_family; // famille d'adresses : AF_INET
    in_port_t      sin_port;   // numéro de port
    struct in_addr sin_addr;   // adresse Internet
};
```

### Exemple pour IPv6
```c
struct sockaddr_in6 {
    sa_family_t     sin6_family;   // famille d'adresses : AF_INET6
    in_port_t       sin6_port;     // numéro de port
    uint32_t        sin6_flowinfo; // informations sur le flux IPv6
    struct in6_addr sin6_addr;     // adresse Internet IPv6
    uint32_t        sin6_scope_id; // identifiant de la portée
};
```
