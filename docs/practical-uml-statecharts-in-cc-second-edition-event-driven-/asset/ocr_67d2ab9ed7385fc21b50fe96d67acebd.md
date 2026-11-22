```
(11)		void onTICK(uint8_t fine_time) { m_state->onTICK(this, fine_time); }

(12)	private:
		void tran(BombState const *target) { m_state = target; }

	private:

(13)	BombState const *m_state; // the state variable
(14)	uint8_t m_timeout; // number of seconds till explosion
		uint8_t m_code; // currently entered code to disarm the bomb
		uint8_t m_defuse; // secret defuse code to disarm the bomb

	private:

(15)	static SettingState const setting;
(16)	static TimingState const timing;

(17)	friend class SettingState;
(18)	friend class TimingState;
	};

	// ................................................................

	#define INIT_TIMEOUT 10 // the initial value of the timeout

(19)	SettingState const Bomb3::setting;
(20)	TimingState const Bomb3::timing;
	void Bomb3::init() {

(21)	m_timeout = INIT_TIMEOUT;
(22)	ran(&Bomb3::setting);
	}

	// ................................................................

	void SettingState::onUP(Bomb3 *context) const {

(23)	if (context->m_timeout < 60) {
		*context->m_timeout);
		BSP_display(context->m_timeout);
		}
	}

	void SettingState::onDOWN(Bomb3 *context) const {
	if (context->m_timeout > 1) {
	--context->m_timeout;
	BSP_display(context->m_timeout);
	}
	}

	void SettingState::onARM(Bomb3 *context) const {
	context->m_code = 0;
(24)	context->tran(&Bomb3::timing); // transition to 'timing'
	}

	// ................................................................
```