Signalgo support http and https protocols too, but in signalgo every protocols architecture are same.if you setting your operation context setting like http,it will work with all protocol because http protocol operation context setting is a little more complicated (use one or two attribute).

lets start:

#1.Create an setting example for your operation context:

```csharp
    /// <summary>
    /// this is your operation context seeting save and use it everywhere you want
    /// </summary>
    public class CurrentUserInfo
    {

        /// <summary>
        /// instade of using OperationContext<CurrentUserInfo>.CurrentSetting you can use CurrentUserInfo.Current to fast access the current setting of context
        /// </summary>
        public static CurrentUserInfo Current
        {
            get
            {
                return OperationContext<CurrentUserInfo>.CurrentSetting;
            }
        }
        /// <summary>
        /// fast access to current user id
        /// </summary>
        public static int UserId
        {
            get
            {
                return Current.UserInfo.Id;
            }
        }

        /// <summary>
        /// simple databse model, save current user loggined to memory and use it everywhere witout query to database
        /// </summary>
        public UserInfo UserInfo { get; set; }

        /// <summary>
        /// you current session will save on here with HttpKey used on top of property
        /// </summary>
        [HttpKey]
        public string Session { get; set; }

        /// <summary>
        /// you can set date time for expire time of session and user have to login again
        /// </summary>
        [HttpKey(KeyType = HttpKeyType.ExpireField)]
        public DateTime ExpireDateTime { get; set; }

        /// <summary>
        /// a simple custome user role for admin users
        /// </summary>
        public bool IsAdmin { get; set; }
        /// <summary>
        /// a simple custome user role for normal users
        /// </summary>
        public bool IsNormalUser { get; set; }
    }
```