return, but would then be very disappointed to learn that was just the result of a reverse stock split.

The easiest and most robust way to handle corporate actions is to rely on a source that tracks and adjusts for these events. For example, in Yahoo Finance there is an Adjusted Close column which is meant to account for all dividends and stock splits. Using this type of data prevents us from having to track the events ourselves, which can be quite onerous. In the absence of these datasets, then we would need to maintain tables of these corporate actions, and create adjusted price and return series that reflect these events.

Even if we are relying on a source that takes into account corporate actions, it is still recommended that we use some standard data checks to make sure that nothing has been missed. As an example, we can use the outlier detection methods discussed later in the chapter to identify stock splits that were missed.

# 6.5.2 Avoiding Survivorship Bias

When working in certain markets, such as equities or corporate bonds, the universe of companies will evolve naturally over time. This will be caused by new companies being created and companies ceasing to exist for a host of reasons. An important consideration for modeling these asset classes is how we handle this evolution of the universe.

In particular, there is a tendency to consider only the current universe of companies in our sample, but there is an inherent bias in this approach. For a company to continue to exist requires that they are somewhat profitable. Companies may cease to exist for many reasons, for example they could go bankrupt, or be part of a merger with another firm. However, if we eliminate all companies that have entered bankruptcy in our analysis, it leads to a potential inflation of results. This bias is referred to as survivorship bias, and is based on this phenomenon that companies that have survived are likely to have been successful in the past. Excluding companies that have not survived excludes all bankrupt firms and may inflate the implied returns.

This effect is magnified if we get the universe of companies in our analysis via an index that selects the firms with the biggest market capitalizations, as the biggest firms today are likely to have been the most successful firms in our backward-looking period of analysis.

The impact of survivorship bias depends on the application that we are pursuing. If we are back-testing a long-only equity strategy, then survivorship bias is a serious concern. This concern would be somewhat mitigated if we were analyzing a long-short strategy, because it might inflate the results of the long parts of the trade but would similarly undermine the results of the short trades.

To avoid survivorship bias and related issues we want to look at the universe at every point in time rather than only the current universe which we know may have bias. This will require us getting access to an additional dataset that is often harder to find. Secondly, we will want to make sure that positions in all firms in the sample are tracked, regardless of whether they ceased to exist at some point.