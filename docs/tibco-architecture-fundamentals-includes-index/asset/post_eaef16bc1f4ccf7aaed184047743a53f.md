
![](img/a5bd06048ef97205a9f6cf516fba3841_178_0.png)

Figure 13-5: Architecture Pattern for Accessing External Systems

Figure 13-6 shows the general procedure for accessing an external system from a policy set. At the time you are designing the solution requiring the policy set, you need to copy the template policy set into a project (remember, it doesn't have to be the project containing the design) and edit the governance agent name that appears in the policy set. You'll have to remember this name because you'll need it later. Then you can reference the policy set from the design element to which it applies and generate the distributed application archive (DAA).

In the administrator you need to create the shared resource template that defines the connection to the external system. The ActiveMatrix Administrator provides dialogs for creating resource templates for all types of external systems referenced in the supplied policy sets. You create the shared resource template by selecting the template type and giving it a name.

Then you create the governance application from the template supplied by ActiveMatrix Service Bus. You name the governance application, taking care to use the same name that you put into the policy set. Next, configure the governance application to reference the shared resource you just created that defines the connection. Finally, you deploy the solution. You create an instance of the shared resource on the target node to which you will deploy the design element using the policy set. You deploy the governance application to the target node, configuring it to use the shared resource instance you just created. Finally, you deploy the design element using the policy set to the target node.

![](img/a5bd06048ef97205a9f6cf516fba3841_179_0.png)

Figure 13-6: Procedure for Accessing External Systems in a Policy Set

Table 13-2 lists the types of policies provided with ActiveMatrix Service Bus that require access to external systems and the corresponding shared resource templates that must be used.

| Policies Involving These Features | Require These Resource Templates |
| :--- | :--- |
| Signing or Decryption | Identity Provider Keystore Provider |
| Signature Verification or Encryption | Trust Provider Keystore Provider |
| Both of the above | Mutual Identity Provider Keystore Provider |
| WssProvider or WssConsumer | WSS Authentication Provider |
| LDAP for authentication | LDAP Authentication Provider |

## An Example: Implementing a Policy Accessing LDAP

Let's take a look at a concrete example in which you want to apply the BasicAuthenticationWithWebAppUsingLDAP.policysets.

The first thing to do is to make a copy of the policy set (which is really a template) and edit the governance application name (Listing 13-2). The listing shows this policy set highlighting the governance application name that is to be replaced. For our example, let's call this the LDAP_Access_Application. Remember the name—you will need it later!

```
Listing 13-2: BasicAuthenticationWithWebAppUsingLDAP.policysets
<?xml version="1.0" encoding="UTF-8"?>
<xp:policySetContainer
 xmlns:xp="http://www.tibco.com/amf/models/externalpolicy"
 xmlns:sca="http://www.oasis-open.org/ns/sca/1.0"
 xmlns:scaext="http://xml.tibco.com/amf/models/sca/extensions"
 xmlns:wsse="http://schemas.xmlsoap.org/ws/2004/09/policy"
 xmlns:tsp="http://xsd.tns.tibco.com/governance/policy/action/2009"
 xmlns:tpc="http://xsd.tns.tibco.com/governance/policy/common/2009"
 xmlns:jmsbt="http://xsd.tns.tibco.com/amf/models/sca/bindingtype/jms"
 xmlns:soapbt="http://xsd.tns.tibco.com/amf/models/sca/binding/soap"
 xmlns:wsappbt="http://xsd.tns.tibco.com/amf/models/sca/implementation
type="webapp"
 xmlns:wsp="http://docs.oasis-open.org/ws-sx/ws-securitypolicy/200702"
 targetNamespace="http://www.example.com/policySets">
<xp:policySet name="BasicAuthenticationPolicySet"
appliesTo="soapbt:binding.soap.service.http/webapp:implementation.web"
provides="scaext:clientAuthentication.basic">
<wsp:Policy template="tpt:BasicAuthentication"
xmlns:tpt="http://xsd.tns.tibco.com/governance/policy/template/2009">
<wsp:All>
<wsp:Policy>
<wsp:All>
<tpa:AuthenticationByJaas>
<tpa:SecurityToken>
<tpa:ExactlyOne>
<!--- Enforce HTTP basic authentication -->
<wsp:HttpBasicAuthentication/>
</tpa:ExactlyOne>
</tpa:SecurityToken>
</tpa:AuthenticationByJaas>
<!--- Replace the sample ResourceInstance attribute value
"DefaultLdapAsp" below with the name of a TIBCO
ActiveMatrix Governance Agent application that
references an "LDAP Authentication" resource instance.
-->
<tpa:SharedResourceLoginModule
ResourceInstance="DefaultLdapAsp"/>
</tpa:AuthenticationByJaas>
</wsp:All>
</wsp:Policy>
</wsp:All>
</wsp:Policy>
</xp:policySet>
</xp:policySetContainer>
```

There is an unfortunate terminology conflict in this file that may lead to confusion. The name of the element being edited is SharedResourceLoginModule, and the name of the attribute being edited is ResourceInstance. Despite these names, the value you are editing refers to the governance application, not the shared resource template that defines the connection to the external system.

After the policy set has been created, you can associate it with the service or composite you want it to govern. Note that if you associate the policy set with a composite, it will apply to all SOAP bindings and WebApp HTTP interfaces in that composite.

Over in the administrator you need to create the shared resource template that defines the connection to the LDAP server. The starting point for this is the Shared Objects menu on the administrator (Figure 13-7).

![](img/a5bd06048ef97205a9f6cf516fba3841_182_0.png)

Figure 13-7: Starting Point for Defining the LDAP Shared Resource

This will bring up the Resource Templates dialog (Figure 13-8). If the resource template you are looking for (in this case the LDAP Connection) is not in the list, click on the +New icon.

This will bring up the Add Resource Template dialog (Figure 13-9). Select the LDAP Connection in the Type pull-down and enter a name for the resource template. Here we have given it the name LDAP_Connection_A. Set the parameters appropriately and click Save.

Next, you need to create the governance application that will manage the interactions with the LDAP server. In the administrator, click on Applications on the menu bar and then +New. This will bring up the dialog of Figure 13-10. Enter LDAP_Access_Application, the application name that you put in the policy set earlier. Make sure the An existing application template button is selected and click Next.

This will bring up the dialog in Figure 13-11. Scroll down and select the LDAP authentication governance agent and select Next.

On the following dialog, Select Done with Application Setup. From this point on, the remainder of the procedure is the same as for any other application being deployed: Create the needed shared resource on the target node; deploy the governance agent to the node, configuring it to use the shared resource; and deploy the solution elements requiring the governance agent.

![](img/a5bd06048ef97205a9f6cf516fba3841_182_1.png)

Figure 13-8: Resource Templates Dialog

![](img/a5bd06048ef97205a9f6cf516fba3841_183_0.png)

Figure 13-9: Add Resource Template Dialog

![](img/a5bd06048ef97205a9f6cf516fba3841_183_1.png)

Figure 13-10: Creating the LDAP_Access_Application

![](img/a5bd06048ef97205a9f6cf516fba3841_184_0.png)

Figure 13-11: Selecting the LDAP Governance Application Template

## Policy Intents

Policy intents are used to describe the abstract policy requirements of a component or the requirements of interactions among components represented by services and references. An intent expresses a need that eventually must be satisfied by a policy set.

ActiveMatrix Service Bus defines policy intents in a number of categories, including:

- SCA Policy Framework section 1.2.2, www.oasis.org/display/Main/Service+Component+Architecture+Specifications
