# Avantgarde

### Quickstart

```cs
using System;
using Avantgarde.Core;

namespace Tests
{
    class Program
    {
        static void Main(string[] args)
        {
            Updater update = new Updater(AppDomain.CurrentDomain.BaseDirectory);
            if(update.CheckForUpdates())
            {
                update.Update();                
            }

            
        }
    }
}
```