This chapter focuses on the developer experience with Azure and Visual Studio 2015. We first cover getting started with the Azure management portal; creating, deploying, and debugging your first application in Azure; and using the portal to monitor and manage your application. The chapter then covers the details of the Azure software development kit (SDK) for Visual Studio to make building and scaling cloud applications easier.

# Note

This chapter is focused on the Azure PaaS offering as related to website hosting and building applications using cloud services. We do not cover Azure IaaS here because that is about setting up and managing virtual machines for your application hosting.

# Create Your Azure Account

Visual Studio 2015 has built-in support for many basic Azure functions, such as creating and deploying a website or set of mobile services. These features require an Azure portal account. This section covers the basics of setting up your portal account, linking it to Visual studio, and managing your Azure subscription. The sections that follow cover creating and deploying an Azure application with Visual Studio and using the Azure Portal to monitor and manage your application.

# Note

Microsoft has also created an Azure SDK for Visual Studio that ships separately. This is covered later in this chapter.

# Azure Account Sign-Up

The first step is to set up your Azure account. Microsoft has a lot of ways for you to get started. This includes a free trial, Microsoft Developer Network (MSDN) benefits/credits, BizSpark benefits for start-ups, monthly credits for Microsoft Partners, pay-as-you-go options, spending limits, prepackaged deals, Enterprise Agreements, and more. You will want to visit http://azure.microsoft.com/en-us/pricing/ for details.

To get started, you will want to sign up for Azure using a Microsoft Live ID. If you have an MSDN subscription, you will want to use the same Live ID associated with your subscription to set up your Azure account. If you have a work or school account, you will want to sign in with that ID. Signing in with the right account ensures that you have access to your Azure benefits.

If you do not have an MSDN subscription or want to create a new account, you can sign up for Azure from the website (azure.microsoft.com) by clicking Free Trial or Buy Now. First, you log in with an existing Live ID (or create a new Live ID account). Next, you sign up for your Azure account using your Live ID. Figure 12.1 shows the sign-in process for setting up a free trial account. The free trial does require a credit card to set up. However, this is for verification purposes only. The account automatically expires and has a spending limit of zero (unless you change these options).