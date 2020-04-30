## What is CoviLights?
CoviLights is a project to create a privacy preserving contact tracing app for Covid-19 contact tracing purposes.

## Motivation
Effective contact tracing is thought to be an important element of maintaining new infections at a low level and controlling community spread of COVID-19. With the ability to track exposure and contacts at large scale and even between strangers, we believe smartphone apps can be a powerful supporting element in contact tracing efforts.

## CoviLights principles 

Since COVID-19 does not stop at borders, we believe contact tracing should be a truly open, global project. And it must be done in a way that protects the privacy of users.

Our apps are built to follow the [CCC principles for contact tracing apps](https://www.ccc.de/en/updates/2020/contact-tracing-requirements):

**1. Epidemiological sense & purpose**

**2. Voluntariness & freedom from discrimination**

**3. Fundamental privacy**

**4. Transparency and verifiability**

**5. No central entity to trust**

**6. Data economy**

**7. Anonymity**

**8. No creation of central movement or contact profiles**

**9. Unlinkability**

**10. Unobservability of communication**

In addition, CoviLights development should follow these principles:

**11. Open access to the project and the code**

Unlike other initiatives, we believe as a global, cross-society challenge, anyone should be able to contribute and leverage the CoviLights project. 

**12. Interoperability**

In order to not split the population of users that use contact tracing apps, we endeavour to be interoperable with as many other COVID-19 contact tracing systems as possible, as long as this can be achieved with violating our other principles.

## Wiki sections

### UX 
[User interface documentation](https://github.com/covilights/Documentation/wiki/User-interface)

### Localization
[Localization documentation](https://github.com/covilights/Documentation/wiki/Localization)

### Related initiatives, solutions, requirements & protocols
* [CCC contact tracing app requirements](https://www.ccc.de/en/updates/2020/contact-tracing-requirements) - our goal is to be in line with these requirements
* [Decentralized Privacy-Preserving Proximity Tracing (DP3T)](https://github.com/DP-3T) - fully decentralized model in line with CCC requirements. Includes SDKs for apps & backends.
* [Pan-European Privacy-Preserving Proximity Tracing (PEPP-PT)](https://github.com/pepp-pt) - documentation only (to date). Not fully decentralized, uses a centralized model (DP3T left PEPP-PT initiative for that reason). Many country and "official" solutions in the EU may be based on this initiative (claim 7 countries "committed" and 40 in the pipeline). 
* [Apple & Google privacy preserving contact tracing initiative](https://www.apple.com/covid19/contacttracing) - homepage of the Apple/Google initiative. Includes the following specs: [Contact Tracing Blueooth spec](https://covid19-static.cdn-apple.com/applications/covid19/current/static/contact-tracing/pdf/ContactTracing-BluetoothSpecificationv1.1.pdf), [Contact Tracing cryptography solution](https://covid19-static.cdn-apple.com/applications/covid19/current/static/contact-tracing/pdf/ContactTracing-CryptographySpecification.pdf) and [Contact Tracing framework API](https://covid19-static.cdn-apple.com/applications/covid19/current/static/contact-tracing/pdf/ContactTracing-FrameworkDocumentation.pdf)

### Communication

We have a Slack group on https://covilights.slack.com. Contact us on covilights@gmail.com for questions or to join the Slack group.

### Who is CoviLights?

CoviLights is a group of people passionate about creating a user friendly, privacy preserving app for COVID-19 contact tracing. There is no company behind this project, just individuals. We are not partnering with governments or other partners, commercial or non-profit. We want to take the politics and company manoeuvring out of the development of this critical piece of health infrastructure. Whoever wants to contribute or collaborate can do so as an open source contributor. No need to ask for permission. Just do it!

## License

The project is licensed under Apache License, Version 2.0

Copyright (c) 2020 CoviLights GbR

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.