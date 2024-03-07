# [What is a Sniffing Attack in System Hacking?](https://www.geeksforgeeks.org/what-is-sniffing-attack-in-system-hacking/)

## Explain a Sniffing attack using non-technical terms.
- In a gossiping situation. Using the Telelphone back in the day and your sibling is eavesdropping on the conversation. 

## What are the two types of sniffing attacks and what are some pros and cons of each approach?

- Passive Sniffing. 
-Pros:
- Undetectable: Since the attacker does not interfere with the network traffic, passive sniffing is hard to detect.
- No Network Disruption: It does not cause any disruption or alteration to the normal network operations, ensuring the attacker remains unnoticed.
- Ease of Use: There are many tools available that can perform passive sniffing with minimal setup, making it accessible for attackers with varying skill levels.

- Cons:

- Network Limitations: Passive sniffing is less effective on modern switched LAN environments where traffic is directed only to the intended recipient, limiting the attacker's ability to capture all network traffic.
- Information Overload: The attacker may capture a large amount of unfiltered data, requiring significant time and effort to sift through for valuable information.

- Active sniffing
- Pros:

- Effective on Switched Networks: Active sniffing can overcome the limitations of passive sniffing in modern networks by forcing the traffic to be directed through the attacker’s machine.
- Targeted: Allows the attacker to target specific devices or traffic, making the data collection more focused and efficient.
Cons:

- Detectable: Active sniffing techniques are more likely to be detected by network security systems because they involve interacting with the network infrastructure.
- Requires More Skill: The attacker needs a better understanding of networking and the tools used for active sniffing, making it more complex to execute.
- Potential Network Disruption: Since it involves manipulating network traffic, there's a risk of causing network issues or disruptions, which could alert administrators to the presence of an attack.

## How does encryption protect traffic against sniffing attacks?
- Confidentiality: Encryption ensures that even if an attacker can capture the data packets traveling through the network (like the postcard in our analogy), they won't be able to understand the information contained within those packets without the decryption key.

- Integrity: Many encryption protocols also include ways to check if the data has been tampered with. This means that if someone tries to alter the encrypted message, the tampering can be detected by the recipient.

- Authentication: Encryption can help verify that the data comes from a legitimate source. This is like knowing that the postcard actually came from your friend and not someone pretending to be them.