### Campsite
| Responsibility  | Collaborators |
| ------------- | ------------- |
| Stores Name  | List  |
| Stores Pricing  | Owner  |
| Stores Occupancy Number  | Entrant |
| Stores Date  | Admin |

### Entrant
| Responsibility  | Collaborators |
| ------------- | ------------- |
| View Campsite  | List  |
| Book Campsite  | Campsite  |
| Search for Campsite  |  |
| Enter Lottery  |  |

### Owner
| Responsibility  | Collaborators |
| ------------- | ------------- |
| View Campsite  | List  |
| Manage Campsite  | Campsite  |
|  View Bookings | Entrant |
|   | |

### Lottery
| Responsibility  | Collaborators |
| ------------- | ------------- |
| Contain Campsite List  | Admin  |
| Contain Entrant List  | Campsite  |
|  Pull Random Entrant | Entrant |
|   |  |