Translations and strings are handled here: https://poeditor.com/projects/view?id=335619

If you want to support translating and localizing CoviLights to your language, please sign up here: https://poeditor.com/join/project/yEiLasu8Mx

If you want us to add a new language so you can contribute it, please contact us on covilights@gmail.com or use the "suggest new language" option in the sign-up link above.

## Guidelines for Developers

When you add a new string, please make sure to fill in the context field for this string with the following information:
* The name of screen on which this string will appear (please reference the screen name in Figma: https://www.figma.com/file/Ij9ViaAUBnmmsidQourBsC/COVID?node-id=0%3A1 )
* If it is a transient or response to an action, the action or condition that will trigger this string (e.g. "if the user rejects to grant the Bluetooth permission")
* If this string appears in combination with another string (title/subtitle/copy for example), please reference those other strings too by their handle.

## Guidelines for Contributors / Translators

A major challenge for Covilights – and many health-based app services – is the nomenclature of disease, and the sensitivity of private health records. The focus here is on improving terminology with a goal of increasing user-base and, ideally, user retention.

### Disease nomenclature

Users are sensitive to being labelled as “sick”. Words like “infection”, “sickness”, “disease” and even “virus” can remind potential service users of the stigma of the condition. 

A second important factor to consider here is the general feeling of burn-out and media saturation experienced by many people regarding the subject of the virus in general. 

Wherever possible, neutrality in terminology should be the mantra.
Do: “You may be carrying COVID-19”
Don’t: “You are infected with the Corona virus”

You get the idea.

### Privacy sensitivity

As we know, people are quite sensibly suspicious of their mobile phones, especially in terms of privacy and security of personal information. Therefore a contact tracing app would do well to reiterate the architectural values of:

Anonymity
Security
Privacy
Encryption


This impacts two areas. Firstly, reassuring the user that mobile GPS records stay completely anonymous, GDPR-compliant, and untraceable. Secondly, that health information likewise can not possibly be traced back to the user or shared in any way. 

### Conclusion

Following this very basic framework should help create an encouraging environment for users, with the aim of increasing app usage and smoothing the onboarding experience as far as possible.  

Next steps

* Evaluate copy and language in app, Git, etc.
* Propose new terminology

Roadmap

* Finalise terminology
* Communications design (website, emails, etc.)
