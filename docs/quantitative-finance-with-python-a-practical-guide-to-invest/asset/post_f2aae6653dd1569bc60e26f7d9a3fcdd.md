
through the array multiple times. While Python contains built-in functionality that encapsulates this sorting functionality, it is important for quants to know how the underlying algorithms work so that they might be able to apply to concepts to solve other more complex problems. Additionally, questions regarding sorting algorithms frequently come up in technical quant interviews.

### 5.9.1 Selection Sort

A selection sort algorithm is a naive sort algorithm that sorts by repeatedly finding the smallest value in the array and placing it at the beginning of the array. To do this, if there are n elements in the array, then we need to loop through the array n times in order to perform this sort algorithm. Please see the corresponding coding sample for the selection sort in the supplementary materials.

### 5.9.2 Insertion Sort

An insertion sort works by iterating sequentially through the array elements and placing the chosen element in the appropriate place in the already sorted portion of the array. This algorithm requires that we perform one loop through the entire array and for each iteration of the loop we must also find its appropriate place in the smaller sorted array. The most naive implementation of this would be to simply iterate through the smaller array as well until we find the right location of the chosen element. This approach would require a nested for loop, or a while loop within for loop. Please see the corresponding coding sample for the insertion sort in the supplementary materials.

An insertion sort algorithm can be improved by finding the right location of each element in the array more efficiently. One way to do this is to use **Binary Search** to find the appropriate location for each element. This could be implemented by replacing the while loop in the above code with a call to the binary search algorithm defined in section 5.8.1.

### 5.9.3 Bubble Sort

A Bubble Sort is a simple sorting algorithm that works by repeatedly swapping elements that are sorted incorrectly until all elements are sorted in the correct order. Because this algorithm only moves elements one place at a time, it is not an efficient algorithm and many comparisons need to be done in order for the algorithm to know it is finished. In particular, the algorithm only knows that the array is sorted if a loop finishes without swapping any elements, which can be the exit criteria for our bubble sort algorithm. Conversely, this algorithm is more efficient than the other algorithms discussed previously in the event that an already sorted array is passed to the algorithm. In the case of a bubble sort, an already sorted array will only require the loop to be traversed a single time. Please see the corresponding coding sample for the bubble sort in the supplementary materials.

### 5.9.4 Merge Sort

Lastly, we consider a merge sort, which is a more involved sorting algorithm based on a divide and conquer approach. The algorithm works by dividing the array in half, and merging the two halves after they have been sorted. This process is called recursively, that is, we break the array into smaller and smaller pieces until we are able to sort them. Once we have broken them into pieces that we are able to sort easily, we then aggregate the already sorted pieces by merging them sequentially. A merge sort algorithm consists of two functions, a merge function that defines how to merge two sorted halves (and preserve the sort order) and an outer function that is called recursively. Please see the corresponding coding sample for a merge sort algorithm in the supplementary materials.

![](img/4b80eed2aec45e14a32c7bb728dac10f_164_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Working with Financial Datasets

## 6.1 INTRODUCTION

At this point in the book, we have built the foundation for tackling quant problems, both in terms of the required programming skills as well as the quant finance theory that will underlie our models. Earlier in the book, in section 1.5, we went over the different stages in a quant project. In the subsequent chapters we laid the groundwork for the model implementation phase, which is of course at the crux of being a quant. In this chapter, we take on different stages of quant projects: data collection and data cleaning. Working with, transforming and cleaning data are imperative skills for quants, and in this chapter we aim to build the readers skillset and introduce them to these concepts. Additionally, we provide an overview of many of the more common data challenges that quants face when solving different types of problems, and also discuss where quants generally turn to find data.

Quants often find that a disproportionate fraction of their time is spent not on implementing cutting edge models but instead working with data. Once the data has been collected, cleaned and validated, then implementing the model is often, but not always, found to be the easiest part. One reason for this is that in finance we tend to work with messy datasets that might have gaps, contain arbitrage or outliers, or need to be adjusted for corporate actions or other events. We also often find ourselves working with large datasets, making it harder to validate our data without a systematic process for doing so.

The way that we engage with data depends on the type of data that we are working with. For example, conducting a quant project that relies on stock price data is inherently very different than working with options data. In one case, we will be concerned about accounting for stock splits, dividends and ensuring that our datasets are free of survivorship bias. In the case of options, we may want to instead focus on the data being arbitrage free and choosing a set of strikes & expiries that are sufficiently liquid. More generally, depending on the type of data that we are working with, we can expect a fairly different frequency, size and overall data structure.

Additionally, some types of data, such as options, are inherently messier than others and will subsequently require more rigorous cleaning & validation processes.

Some of the most common challenges that we face when working with financial data include:

- Cleaning data in a robust, consistent way
- Handling gaps in different parts of our data
- Handling extremely large data sets
- Structuring the data in an optimal way
- Building robust data integrity checks to ensure high quality data

In the remainder of this chapter, we discuss how these challenges tend to present themselves in different markets, and the potential approaches for handling each of these challenges.

## 6.2 DATA COLLECTION

### 6.2.1 Overview

The first step in the data collection process is to identify a proper source for the data that you need. In some cases this process will be trivial, and in other cases it will be quite onerous. Depending on the source and type of data that we are working with, the format of the underlying data might be quite different. For example, in some cases the data might be exposed to us through access to a database. In other cases, we might be able to download a CSV file from a website or other shared location. We will find this to be true for many open-source financial datasets, such as the Fama-French factors that are publicly downloadable on Ken French’s website. In some cases we may be able to retrieve our data via a call to an API that is available either through Python, or through an external provider. One example of this is yahoo finance data, which has an API in Python that we can leverage, within the pandas module, that enables us to access the data directly. Use of an API is generally the preferred approach to accessing data for our models to process, as it is the most automated method and requires less dependence on the structure of the underlying data source. Further, it makes changes behind the scenes to the data source more likely to integrate seamlessly into our process.

Once we have identified the proper source, and analyzed the type of connection that will be required to obtain data from it, the next step is to build an automated process to retrieve the data from this source. Generally this will be done by building a piece of code in Python that retrieves the data from the source, parses it, and stores it in a friendly format for the ensuing models to process.

### 6.2.2 Reading & Writing Files in Python

In many situations, the data collection process will involve reading from a file in a shared location, such as a CSV or text file. Python provides tools for easily reading
