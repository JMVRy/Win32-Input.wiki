# Documentation

This is the documentation on the methods within the `MouseOperations` class and the `InputOperations` class. Both are static classes, so there's no need to instantiate them to do the cool things.

The formatting of the methods goes like the following: [`MethodName`](#documentation)`( [Paramaters, if there exists any] ) -> [Return type, or void if none]`. If you wish to get more information about a specific method, click on the linked part to see more information.

## MouseOperations

MouseOperations contains the following public methods:
- [`FindWindowByCaption`]()`( string ) -> IntPtr`
- [`GetPixelColor`]()`( MouseOperations.MousePoint ) -> MouseOperations.Color`
- [`GetPixelColor`]()`( IntPtr, MouseOperations.MousePoint ) -> MouseOperations.Color`
- [`GetPixelColor`]()`( int, int ) -> MouseOperations.Color`
- [`GetPixelColor`]()`( IntPtr, int, int ) -> MouseOperations.Color`
- [`SetCursorPosition`]()`( int, int ) -> void`
