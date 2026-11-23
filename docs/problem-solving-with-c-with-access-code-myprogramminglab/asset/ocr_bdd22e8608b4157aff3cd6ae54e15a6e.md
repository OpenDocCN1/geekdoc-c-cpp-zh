+   7. //Uses iostream and cstdlib:
+   
+   template<class T>
+   T Pair<T>::get_element(int position) const
+   {
+       if (position == 1)
+           return first;
+       else if (position == 2)
+           return second;
+       else
+       {
+           cout << "Error: Illegal pair position.\n";
+           exit(1);
+       }
+   }

+   8. There are no natural candidates for the default initialization values, so this constructor does nothing, but it does allow you to declare (uninitialized) objects without giving any constructor arguments.
+   
+   template<class T>
+   Pair<T>::Pair()
+   {
+       //Do nothing.
+   }

+   9. //Class for a pair of values, the first of type T1
+   //and the second of type T2:
+   template<class T1, class T2>
+   class HeterogeneousPair
+   {
+   public:
+       HeterogeneousPair();
+       HeterogeneousPair(T1 first_value, T2 second_value);
+       void set_first(T1 value);
+       void set_second(T2 value);
+       T1 get_first() const;
+       T2 get_second() const;
+   
+   private:
+       T1 first;
+       T2 second;
+   };
+   
+   The member function definitions are as follows:
+   
+   template<class T1, class T2>
+   HeterogeneousPair<T1, T2>::HeterogeneousPair( )
+   {
+       //Do nothing.
+   }