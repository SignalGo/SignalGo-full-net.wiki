With this attributes you can limit send and receive any class and property of class or methods and method parameters.
Why we must using the data exchanger attributes?

1. We don't want to send some properties or types to client or receive from clients.

2. This limitation will help us to improvement our server or client speed of send and receive data,because server or client don't send any data that we don't need them.

3. Security reason,for exmaple you don't want send Password property to client insinde of any methods or you don't want to receive permission property from client because you are save all data to database with 1 line of code and you are using model of database that you don't want to change model and don't want to set null of properties manually in methods.

# How to use?

