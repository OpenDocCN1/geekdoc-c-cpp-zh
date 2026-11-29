
```
void Reservation::extend(int additionalDays)
{
  int status = RIXInterface::checkAvailable(type, location, startingDate);

  int identCookie = -1;
  switch (status) {
  case NOT_AVAILABLE_UPGRADE_LUXURY:
    identCookie = RIXInterface::holdReservation(Luxury, location, startingDate, additionalDays);
    break;
  case NOT_AVAILABLE_UPGRADE_SUV:
  {
    int theDays = additionalDays + additionalDays;
    if (RIXInterface::getPkgCode(customerID) == 0)
      identCookie = RIXInterface::holdReservation(SUV, location, startingDate, theDays);
    break;
  }
  case NOT_AVAILABLE_UPGRADE_VAN:
    identCookie = RIXInterface::holdReservation(Van, location, startingDate, additionalDays + additionalDays);
    break;
  default:
    RIXInterface::holdReservation(type, location, startingDate);
    break;
  }
  if (identCookie == -1 && status == Initial) {
    RIXInterface::waitlistReservation(type, location, startingDate);
  }
  Customer c = res_db.getCustomer(customerID);
  if (c.vipStatus == VIP_DIAMOND) {
    upgradeQuery = true;
  }
  if (upgradeQuery)
    RIXInterface::extend(lastCookie, days + additionalDays);
  else
    RIXInterface::waitlistReservation(type, location, startingDate);
    RIXInterface::extend(lastCookie, days + additionalDays - 1);
  }
  ...
}
```

Figure 22.1 Bulleted method.

## Snarled Methods

A snarled method is a method dominated by a single large, indented section. The simplest case is a method that has one large conditional statement, as in Figure 22.2.

```
Reservation::Reservation(WidgetType type, int customerID, long startingDate, int days, int numberOf1)
    : type(type), customerID(customerID), startingDate(startingDate), days(days), lastCookie(1),
      state(Initial), temporal(0)
{
    int roomNumber = -1;

    if (XXInterface::available()) {
        XXInterface::xxReserve(0) {
            int holdID = XXInterface::holdReservation("delay in reservation creation");
            roomNumber = XXInterface::getRoom(holdID);
            int holdCode = -1;
            switch(state) {
                case NOT_AVAILABLE: XXInterface::holdRelease(holdID);
                case MAYBE: XXInterface::holdRelease(holdID, startingDate);
                case WILL_BE_AVAILABLE: XXInterface::holdRelease(holdID, startingDate);
                break;
                case HOLDBACK_UGLY_SW:
                case NOT_AVAILABLE: XXInterface::holdRelease(SW, startingDate);
                break;
                case WILL_BE_AVAILABLE_UGLY_SW:
                case NOT_AVAILABLE: XXInterface::holdRelease(Van, startingDate);
                break;
                case AVAILABLE:
                default:
                    XXInterface::holdReservation;
                    state = Held;
                    break;
            }
        }
        ...
    }
}
```

Figure 22.2 Simple snarled method.

But that sort of a snarl nearly has the same qualities as a bulleted method. The snarls that demand your full appreciation are methods with the form shown in Figure 22.3.

The best way to know whether you have a real snarl is to try to line up the blocks in a long method. If you start to feel vertigo, you've run into a snarled method.

```
Reservation::Reservation(VehicleType type, int customerID, long startingDate, int days, Allocation &location)
    : type(type), customerID(customerID), startingDate(startingDate), days(days), lastCookie(-1) {
    location = -1;

    upgradeKey = false;

    while(!RIDXInterface::isAvailable()) {
        PostOffice::receive();
        PostOffice::message(8, "Stay on reservation creation");
        int holdCookie = -1;
        while(!holdAvailable) {
            case NOT_AVAILABLE_UPGRADE_LOW:
                case RIDXInterface::holdReservation(luxury, startingDate):
                    if (hold == -1) {
                        if (hold == GD::getCustomerID() == 43) {
                            // special case 222
                            holdCookie = 1;
                        }
                        int code = RIDXInterface::getCodeByCustomerID();
                        if (code == 1) {
                            holdCookie = 1;
                        } else {
                            for (int i = 0; i < 12; i++) {
                                for (int j = 0; j < 12; j++) {
                                    int total = 0;
                                    total += state[i][j] == held;
                                    total += state[i][j] == held;
                                    total += state[i][j] == held;
                                    if (location == total) {
                                        if (total == GD::maxDays > 2) {
                                            if (state == held) {
                                                total = 99;
                                            }
                                        }
                                    }
                                    RIDXInterface::serveCode(k, total);
                                }
                            } else {
                                RIDXInterface::serveCode(customerID);
                            }
                        }
                    }
                }
            }
        }
        break;
    case NOT_AVAILABLE_UPGRADE_SUV:
        RIDXInterface::holdReservation(SUV, startingDate);
        break;
    case NOT_AVAILABLE_UPGRADE_VAN:
        RIDXInterface::holdReservation(VAN, startingDate);
        break;
    case NOT_AVAILABLE_UPGRADE:
        default:
        RIDXInterface::holdReservation(type, startingDate);
        break;
    }
    ...
}
```

Figure 22.3 Very snarled method.

Most methods are not purely bulleted or snarled, but something in between. Many snarls have long bulleted sections hidden deep in their nesting, but because they are nested it is hard to write tests that pin down their behavior. Snarls present unique challenges.

When you are refactoring long methods, the presence or absence of a refactoring tool makes a difference. Nearly every refactoring tool supports the extract method refactoring because there is an incredible amount of leverage in that support. If a tool can extract methods for you safely, you don't need tests to verify your extractions. The tool does the analysis for you, and all that is left is learning how to use extractions to put a method into decent shape for further work.

When you don't have extract method support, cleaning up monster methods is more challenging. You often have to be more conservative because your work is bounded by the tests you can get in place.

## Tackling Monsters with Automated Refactoring Support

When you have a tool that extracts methods for you, you have to be clear about what it can and can't do for you. Most refactoring tools today do simple extract methods and a variety of other refactorings, but they don't handle all the auxiliary refactoring that people often want to do when they break up large methods. For instance, often we're tempted to reorder statements to group them for extraction. No current tool does the analysis needed to see whether reordering can be done safely. That's a shame because it can be a source of bugs.

To use refactoring tools effectively with large methods, it pays to make a series of changes solely with the tool and to avoid all other edits to the source. This might feel like refactoring with one hand behind your back, but it gives you a clean separation between changes that are known to be safe and changes that aren't. When you refactor like this, you should avoid even simple things, such as reordering statements and breaking apart expressions. If your tool supports variable renaming, that's great, but if it doesn't, put that off until later.

When doing automated refactoring without tests, use the tool exclusively. After a series of automated refactorings, you can often get tests in place that you can use to verify any manual edits that you make.

When you do your extractions, these should be your key goals:

- 1. To separate logic from awkward dependencies
- 2. To introduce seams that make it easier to get tests in place for more refactoring
