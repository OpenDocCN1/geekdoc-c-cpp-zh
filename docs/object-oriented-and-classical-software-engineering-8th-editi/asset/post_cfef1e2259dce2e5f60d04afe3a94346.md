

### FIGURE 11.3 The initial glossary of the MSG Foundation case study.

- Balance: the amount of the loan still owing
- Capital: synonym for principal
- Closing costs: other costs involved in buying a house, such as legal costs and various taxes
- Deposit: an initial installment toward the total cost of the house
- Escrow account: a savings account managed by the finance company into which the weekly installments toward the annual insurance premium and annual real-estate tax payment are deposited, and from which the annual insurance premium and the annual real-estate tax payment are paid
- Interest: a cost of borrowing money, computed as a fraction of the amount owing
- Mortgage: a loan in which real estate is pledged as security for the loan
- P & I: abbreviation for "principal and interest"
- Points: a cost of borrowing money, computed as a fraction of the total amount borrowed
- Principal: the lump sum borrowed
- Principal and interest: an installment payment consisting of the interest plus the fraction of the principal for that installment

payment (P & I plus insurance plus real-estate taxes) exceeds 28 percent of the borrower's total income.

In addition to the monthly payments, the finance company almost always wants to be paid a lump sum up front in return for lending the money to the borrower. Typically, the finance company will want 2 percent of the principal ("2 points"). In the case of the $90,000 loan, this amounts to $1800.

Finally, there are other costs involved in buying a house, such as legal costs and various taxes. Consequently, when the contract to buy the $100,000 house is signed (when the deal is "closed"), the closing costs (legal costs, taxes, and so on) plus the points can easily amount to $7000.

The initial glossary of the MSG Foundation domain is shown in Figure 11.3.

The initial business model of the MSG Foundation case study is now constructed.

## Case Study 11.7 Initial Business Model: The MSG Foundation Case Study

Members of the development organization interview various managers and staff members of the MSG Foundation and discover the way the Foundation operates. At the start of each week, the MSG Foundation estimates how much money will be available that week to fund mortgages. Couples whose income is too low to afford a standard mortgage to buy a home can apply at any time to the MSG Foundation for a mortgage. An MSG Foundation staff member first determines whether the couple qualifies for an MSG mortgage and then determines whether the MSG Foundation still has sufficient funds on hand that week to purchase the home. If so, the mortgage is granted and the weekly mortgage repayment is computed according to the MSG Foundation's rules. This repayment amount may vary from week to week, depending on the couple's current income.

The corresponding part of the business model consists of three use cases: Estimate Funds Available for Week, Apply for an MSG Mortgage, and Compute Weekly Repayment Amount. These use cases are shown in Figures 11.4, 11.5, and 11.6, respectively, and the corresponding initial use-case descriptions appear in Figures 11.7, 11.8, and 11.9, respectively.

Consider the use case Apply for an MSG Mortgage (Figure 11.5). The actor on the right is Applicants. But is Applicants really an actor? Recall from Section 11.4.3 that an actor is a user of a software product. However, applicants do not use the software product. They fill in a form. Their answers are then entered into the software product by an MSG staff member. In addition, they may ask questions of the staff member or answer questions put to them by the staff member. But regardless of their interactions with MSG staff members, applicants never interact with the software product.1

- First, the Applicants initiate the use case. That is, if a couple does not apply for a mortgage, this use case never occurs.
- Second, the information that the MSG Staff Member gives to the software product is provided by the Applicants.
- Third, in a sense, the real actor is the Applicants; the MSG Staff Member is merely an agent of the Applicants.

For all these reasons, Applicants is indeed an actor.

Now consider Figure 11.6, which depicts the use case Compute Weekly Repayment Amount. The actor on the right is now Borrowers. Once an application has been granted, the couple who applied for the mortgage (the **Applicants**) became **Borrowers**. But even as borrowers they do not interact with the software product. As before, only MSG staff members can enter information into the software product. Nevertheless, again use case is initiated by actor **Borrowers** and again the information entered by the **MSG Staff Member** is supplied by **Borrowers**. Accordingly, **Borrowers** is indeed an actor in the use case shown in Figure 11.6.

Another aspect of the MSG Foundation business model concerns the investments of the MSG Foundation. At this initial stage details are not yet known regarding the buying and selling of investments or how investment income becomes available for mortgages, but it is certainly clear that the use case Manage an Investment shown in Figure 11.10 is an essential part of the initial business model. The initial description appears in Figure 11.11; in a future iteration, details of how investments are handled will be inserted.

For conciseness, the four use cases of Figures 11.4, 11.5, 11.6, and 11.10 are combined into the use-case diagram of Figure 11.12.

Now the initial requirements have to be drawn up.

### FIGURE 11.4 The Estimate Funds Available for Week use case of the initial business model of the MSG Foundation case study.

![](img/9419ba816871e73387125a555808e12e_343_0.png)

### FIGURE 11.5 The Apply for an MSG Mortgage use case of the initial business model of the MSG Foundation case study.

![](img/9419ba816871e73387125a555808e12e_344_0.png)

### FIGURE 11.6 The Compute Weekly Repayment Amount use case of the initial business model of the MSG Foundation case study.

![](img/9419ba816871e73387125a555808e12e_344_1.png)

### FIGURE 11.7 The description of the Estimate Funds Available for Week use case of the initial business model of the MSG Foundation case study.

| Brief Description |
|---|
| The Estimate Funds Available for Week use case enables an MSG Foundation staff member to estimate how much money the Foundation has available that week to fund mortgages. |
| Step-by-Step Description |
| Not applicable at this initial stage. |

### FIGURE 11.8 The description of the Apply for an MSG Mortgage use case of the initial business model of the MSG Foundation case study.

| Brief Description |
| :--- |
| When a couple applies for a mortgage, the Apply for an MSG Mortgage use case enables an MSG Foundation staff member to determine whether they qualify for an MSG mortgage and, if so, whether funds are currently available for the mortgage. |
| Step-by-Step Description |
| Not applicable at this initial stage. |

### FIGURE 11.9 The description of the Compute Weekly Repayment Amount use case of the initial business model of the MSG Foundation case study.

| Brief Description |
| :--- |
| The Compute Weekly Repayment Amount use case enables an MSG Foundation staff member to compute how much borrowers have to repay each week. |
| Step-by-Step Description |
| Not applicable at this initial stage. |

### FIGURE 11.10 The Manage an Investment use case of the initial business model of the MSG Foundation case study.

![](img/9419ba816871e73387125a555808e12e_345_0.png)

### FIGURE 11.11 The description of the Manage an Investment use case of the initial business model of the MSG Foundation case study.

| Label | Content |
|---|---|
| Brief Description | The Manage an Investment use case enables an MSG Foundation staff member to buy and sell investments and manage the investment portfolio. |
| Step-by-Step Description | Not applicable at this initial stage. |

### FIGURE 11.12 The use-case diagram of the initial business model of the MSG Foundation case study.

![](img/9419ba816871e73387125a555808e12e_346_0.png)

## Case Study 11.8 Initial Requirements: The MSG Foundation Case Study

The four use cases of Figure 11.12 comprise the business model of the MSG Foundation. However, it is not immediately obvious whether they are all requirements of the MSG Foundation software product that is to be developed. Recall that what the client wants is "a pilot project, namely, a software product that will perform

