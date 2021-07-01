# What are predefined variants?

predefined variants are a list of variants that were made by the custom variants community. They are supposed to be easier to use than making your own custom variant using 5DFen. Unlike making your own custom variant, using predefined variants requires no editing of the code and can be used by people with the visual studio version as well as the compiled .exe version.


# Predefined Variants List

The list of predefined variants can be found [here](https://github.com/GHXX/FiveDChessDataInterface/blob/master/FiveDChessDataInterface/Resources/JsonVariants.json) along with the authors of each variant as well as the 5DFen for each variant.


# Adding Predefined Variants

If at some point you want to suggest your own variant for the predefined variants list, you may go to the Jason file with all the other predefined variants (link is written above) and click edit.
![](file:///C:/Users/echun/OneDrive/Pictures/GHXX%20Repo%20Screenshots/Screenshot_2.png)
Then you may edit the JSON and add your variant. Please keep in mind that you have to follow to correct syntax to add your variant. Once you are done editing the JSON file, you may write a commit message describing what you have changed (recommended). Then, you can click on the suggest change button and create a pull request. Once the pull request is submitted several checks will be done to ensure that all changes follow the dot net framework. If your change has failed any of the checks please review your changes and make sure that there are no syntax errors. Once you successfully submit a pull request it will be reviewed by someone. If you pass the review your change will be added to the master branch of the data interface.