```
#endif
				((QEvent *)Q_ROM_PTR(QF_pCB_->queue))[i_act->tail].par;
(19)			if (i_act->tail == (uint8_t)0) {					/* wrap around? */
(20)				 i_act->tail = Q_ROM_BYTE(QF_pCB_->end); /* wrap the tail */
				 }
(21)			 --i_act->tail;					 /* always decrement the tail */
			 }
			 /* determine the highest-priority AO ready to run */
(22)		 if (QF_readySet_ != (uint8_t)0) {
			#if (QF_MAX_ACTIVE > 4)
(23)				 if ((i_readySet_ & 0xF0) != 0) {		 /* upper nibble used? */
(24)					 p = (uint8_t)(Q_ROM_BYTE(log2kup[QF_readySet_ >> 4]) + 4) + 4);
				 }
			#else
				 /* upper nibble of QF_readySet_ is zero */
			#endif
(25)				 p = Q_ROM_BYTE(log2kup[QF_readySet_]);
			 }
			 else {
(26)				 p = (uint8_t)0;				 /* break out of the loop */
			 }
(27)		 } while (p > pin);					 /* is the new priority higher than initial? */
(28)		 QF_currPrio_ = pin;					 /* restore the initial priority */
(29)	 }
```

+   (1) The QK-nano scheduler must necessarily be a reentrant function. The scheduler is always invoked with interrupts locked but might need to unlock interrupts internally to launch a task.

+   (2) The stack variable 'p' will hold the priority of the new highest-priority active object (task) ready to run.

> NOTE
> 
> The 'p' variable *must* necessarily be allocated on the stack, because each level of preemption needs to compute a separate copy of the highest-priority active object ready to run. The compiler should never place the 'p' variable in a static memory. For that reason the QK_schedule_() function is declared as "reentrant" in line (1).

+   (3.4) The highest-priority active object with a not-empty event queue is quickly found out by means of the binary-logarithm lookup table, exactly the same way as already explained in Listing 12.16(16-18).