## Security considerations

* Authentication an Authorization: This becomes a critical factor when the service anticipates a significant amount of users. Although authentication methods were not implemented in this project's service, ensuring basic security was addressed by contemplating the use of authentication tokens in the design diagrams. More robust mechanisms such as OAuth or JWT could be implemented for enhanced security measures.

* Data Encyption: Given that the project integrates external services like Firebase and Google Cloud Natural Language API, certain sensitive information such as API keys or data transmitted between components must remain confidential. One approach to safeguarding this information is through encryption methods.

## Scalability Considerations
* Horizontal Scalability: The use of different cloud functions allows for Horizontal Scalability to accomodate increasing workloads and user demand.
* Database: The use of a noSQL database makes it easy to add new dishes to the menu as well as more future features without disrupting the information already stored.