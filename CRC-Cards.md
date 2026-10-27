### Campsite
| Responsibility  | Collaborators |
| ------------- | ------------- |
| Stores Name  | List  |
| Stores Pricing  | Owner  |
| Stores Occupancy Number  | Entrant |
| Stores Available Date  | Admin |
| Stores Reserved Date  | Reservation |
| Verifies Date Availability | Entrant |

### Entrant
| Responsibility  | Collaborators |
| ------------- | ------------- |
| View Campsite  | List  |
| Book Campsite  | Campsite  |
| Search for Campsite  | Campsite |
| Enter Lottery  | Lottery |

### Owner
| Responsibility  | Collaborators |
| ------------- | ------------- |
| View Campsite  | List  |
| Manage Campsite  | Campsite  |
|  View Bookings | Entrant |

### Lottery
| Responsibility  | Collaborators |
| ------------- | ------------- |
| Contain Campsite List  | Admin  |
| Contain Entrant List  | Campsite  |
| Selects Random Winning Entrant from Waitlist | Entrant, Waitlist |

### Admin
| Responsibility  | Collaborators |
| ------------- | ------------- |
| Remove Campsite | Campsite  |
| Remove Profile  | Entrant  |
| Browse Campsite | Campsite |
| Browse Profile  | Entrant |
| Review notification and message logs| Notification  |
| Enforces policy guidelines | Owner |
| Remove violating users | Entrant |

### Reservation
| Responsibility  | Collaborators |
| ------------- | ------------- |
| Stores Booked Date | Entrant  |
| Stores Booking Status  | Campsite  |

### Waitlist
| Responsibility  | Collaborators |
| ------------- | ------------- |
| Manages active entrant list | Entrant  |
| Enforces max waitlist capacity limit | Campsite  |
| Passes Entrants | Lottery |

### Image
| Responsibility  | Collaborators |
| ------------- | ------------- |
| Stores images  | Campsite  |
| Allows browsing and removal  | Admin  |

### Notification
| Responsibility  | Collaborators |
| ------------- | ------------- |
| Stores Notification details | Entrant  |
| Tracks messages  | Owner  |
| Maintain notification/message logs | Admin |
