# What are predefined variants?

predefined variants are a list of variants that were made by the custom variants community. They are supposed to be easier to use than making your own custom variant using 5DFen. Unlike making your own custom variant, using predefined variants requires no editing of the code and can be used by people with the visual studio version as well as the compiled .exe version.


# Predefined Variants List

The list of predefined variants can be found [here](https://github.com/GHXX/FiveDChessDataInterface/blob/master/FiveDChessDataInterface/Resources/JsonVariants.json) along with the authors of each variant as well as the 5DFen for each variant.


# Adding Predefined Variants

If at some point you want to suggest your own variant for the predefined variants list, you may go to the JSON file with all the other predefined variants (link is written above) and click edit.
![](https://media.discordapp.net/attachments/845182866039373825/860177118037147670/Screenshot_2.png?width=1440&height=495)
Then you may edit the JSON and add your variant. Please keep in mind that you have to follow to correct syntax to add your variant. Once you are done editing the JSON file, you may write a commit message describing what you have changed (recommended).
![](https://cdn.discordapp.com/attachments/845182866039373825/860177530677362698/Screenshot_3.png)
Then, you can click on the suggest change button and create a pull request.
![](https://cdn.discordapp.com/attachments/845182866039373825/860178228648083486/Screenshot_4.png)
Once the pull request is submitted several checks will be done to ensure that your changes meet certain requirements (e.g. Correct JSON syntax). Keep in mind that first-time contributors will need a maintainer to initiate the checks.
![](https://cdn.discordapp.com/attachments/845182866039373825/860178641145167872/Screenshot_6.png)
![](https://cdn.discordapp.com/attachments/845182866039373825/860179494862323742/Screenshot_7.png)
If your change has failed any of the checks please review your changes and make sure that there are no syntax errors. Once you successfully submit a pull request it will be reviewed by a maintainer.
![](https://cdn.discordapp.com/attachments/845182866039373825/860179525337612318/Screenshot_8.png)
If you pass the review your change will be added to the master branch of the data interface.