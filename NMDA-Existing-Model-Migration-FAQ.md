This page provides answers for common questions related to migrating existing models to NMDA style models.

<a name="Q1"></a>
### Q 1. When is it necessary to wait for updated versions of non-NMDA style published models (e.g. [ietf-interfaces.yang](https://tools.ietf.org/html/rfc7223)) before updating an augmenting model to conform to NMDA?
It is only necessary to wait if the augmenting model needs to augment a container in the state tree that has no direct equivalent in the config tree.  This is perhaps best illustrated through two examples:
1. If an existing model augments `if:interfaces-state` and needs to move to NMDA structure, then it can be changed to augment `if:interfaces` instead, and it has no direct dependency on an updated version of ietf-interfaces.yang.
1. However, If an existing model augments `if:interfaces-state/statistics` and needs to move to NMDA structure, then it must wait until an updated version of `ietf-interfaces.yang` is available that provides the equivalent `if:interfaces/statistics` container to augment from.

<a name="Q2"></a>
### Q 2. If we have an non-NMDA draft in progress then is it OK to publish the non NMDA model followed by an NMDA version?
No, this is not recommended because it is likely to confusion in the industry.  It is unlikely to increase market adoption because implementors are likely to know that the module will soon be updated to be NMDA compliant, perhaps requiring a non backwards compatible v2 version.
Instead, if the model is still in draft form it should be immediately updated to NMDA style before being published, and if necessary, an additional transient "-state" module could be published.  E.g. as described in [NMDA Modelling FAQ](https://github.com/netmod-wg/FAQ/wiki/NMDA-Modelling-FAQ).  This allows everyone to work with the long term model structure now.


