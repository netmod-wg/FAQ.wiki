This page provides answers for common questions related to implementing NMDA.
# Table of Contents
1. [What does it mean for a server to be NMDA compliant?](#Q1)
2. [In which situations can \<intended\> differ from \<running\>?](#Q2)
3. [Does an NMDA compliant implementation have to expose the \<operational\> datastore?](#Q3)
4. [Can I find out whether a device has \<intended\> that can differ from \<running\>?](#Q4)
5. [Does a server have to expose \<operational\> to be NMDA compliant?](#Q5)
6. [Can a device only support configuration and no operational state?](#Q6)
7. [Can a device only support operational state and not be configurable?](#Q7)


# Questions
<a name="Q1"></a>
### Q 1. What does it mean for a server to be NMDA compliant?
A server is NMDA-compliant if:
1. It exposes access to \<operational\>.
2. It implements the applied config for all modules it advertises for \<operational\>.

<a name="Q2"></a>
### Q 2. In which situations can \<intended\> differ from \<running\>?
For many simple systems, \<intended\> will be identical to \<running\>. However, if a system support inactive configuration (configuration that is marked as not to use) or it supports some for of template expansion of the configuration in \<running\>, then \<intended\> can be different from \<running\>.

<a name="Q3"></a>
### Q 3. Does an NMDA compliant implementation have to expose the \<intended\> datastore?
No, it is not necessary.

Exposing \<intended\> is useful if a system supports mechanisms that allow \<intended\> to differ from \<running\>.

If \<intended\> always matches \<running\> then an implementation may choose to expose \<intended\> by trivially returning the same data as in \<running\>.

If \<intended\> can differ from \<running\> then implementations are still not required to expose \<intended\>, but it may be a good idea to do so to allow clients to access the intended configuration used by a device.

<a name="Q4"></a>
### Q 4. Can I find out whether a device has \<intended\> that can differ from \<running\>?
There is currently no easy and general mechanism to obtain the information whether a device conceptually has \<intended\> that may differ from \<running\>.  Support for retrieving such datastore properties was left for future work on NETCONF/RESTCONF 2.0.

<a name="Q5"></a>
### Q 5. Does a server have to expose \<operational\> to be NMDA compliant?
Yes, for a server to be regarded as NMDA compliant it must expose \<operational\>.  Also see [Q 1. What does it mean for a server to be NMDA compliant?](#Q1).

However, an NMDA compliant server could expose \<operational\>, but indicate in YANG library that no YANG modules are supported in \<operational\>.

<a name="Q6"></a>
### Q 6. Can a device only support configuration and no operational state?
Yes.  An NMDA compliant server could support \<operational\> but via YANG library indicate that YANG modules are only supported in \<running\> and not supported in \<operational\>.

However, this also means that the client has no way of seeing what configuration is actually applied to the device.  It can only see what the device has been asked to do but reading from \<running\> or \<intended\>.

<a name="Q7"></a>
### Q 7. Can a device only support operational state and not be configurable?
Yes.  An NMDA compliant server could support \<operational\> but via YANG library indicate that YANG modules are only supported in \operational\> and not supported in \<running\>.
